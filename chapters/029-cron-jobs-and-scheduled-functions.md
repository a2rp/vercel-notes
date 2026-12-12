# Chapter 029: Cron Jobs and Scheduled Functions

## What you will learn

A cron job runs a task at a scheduled time without a person visiting the site. Examples include cleaning expired records, refreshing a public feed, or sending a daily report. This chapter explains Vercel Cron Jobs, cron expressions, route handlers, authentication, safe task design, and operational checks. Vercel documentation now describes Cron Jobs as a legacy feature that will migrate to the newer Schedules product, so this chapter teaches Cron Jobs while directing new production designs to check Schedules before committing to a long-lived architecture.

## How a Vercel Cron Job works

A Cron Job is configured with a path and a cron expression. On schedule, Vercel makes an HTTP `GET` request to that path on the project's **production deployment**. The route then executes as a Vercel Function. A cron definition does not contain your job code; it calls an endpoint in your application.

Cron Jobs are useful for predictable, relatively short work:

- Remove expired invitations or temporary rows.
- Refresh a cache or materialized summary.
- Call an external API on a regular schedule.
- Send a report or reminder to an eligible group.

If a task needs durable retries, long-running execution, many parallel items, or guaranteed processing of each unit of work, a simple scheduled HTTP invocation may not be enough. Use the scheduled endpoint to enqueue work or start a workflow/queue, then process work with the appropriate durable mechanism. Chapter 030 covers queues and asynchronous workflows.

## Define a schedule in `vercel.json`

The standard configuration uses a five-field cron expression: minute, hour, day of month, month, and day of week. Vercel Cron expressions use UTC. For example:

```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "crons": [
    {
      "path": "/api/cron/cleanup",
      "schedule": "30 2 * * *"
    },
    {
      "path": "/api/cron/refresh-feed",
      "schedule": "0 */6 * * *"
    }
  ]
}
```

The first entry requests `/api/cron/cleanup` every day at 02:30 UTC. The second calls `/api/cron/refresh-feed` every six hours. Keep the path starting with `/`, and check the current syntax limitations before deploying. Cron strings have five fields; avoid assuming a six-field seconds format is supported. Vercel documents restrictions such as UTC scheduling and unsupported month/day names. For a local time like 09:00 in India, convert it to UTC (03:30 UTC), and remember that some local zones shift for daylight saving time while UTC does not.

Vercel automatically registers configured jobs for the production deployment. The exact plan-based frequency and invocation limits can change. Current Cron Jobs documentation has announced migration toward Schedules; check its limits and lifecycle documentation before deciding a schedule is sufficiently frequent for your application. A configured schedule may be valid syntactically but exceed plan limits or not run at the frequency you expect.

## Add a protected route

The endpoint is still a public URL unless protected. Set a random `CRON_SECRET` environment variable for Production (and any other environment you intentionally use for manual testing). Vercel sends it as a bearer token in the `Authorization` header when invoking the cron. Do not commit the secret.

Illustrative Next.js App Router handler:

```ts
// app/api/cron/cleanup/route.ts
export async function GET(request: Request) {
  const secret = process.env.CRON_SECRET;
  const authorization = request.headers.get("authorization");

  if (!secret || authorization !== `Bearer ${secret}`) {
    return Response.json({ error: "Unauthorized" }, { status: 401 });
  }

  const deleted = await deleteExpiredInvitations({ before: new Date() });
  return Response.json({ ok: true, deleted });
}
```

`deleteExpiredInvitations` represents application code. Keep the task bounded and observable. For high-security systems, use the platform's documented verification approach, a constant-time comparison where appropriate, network/protection rules that preserve the cron request, and provider-specific auth protections. Avoid logging the secret or echoing authorization headers. Do not rely only on a user-agent string: it is useful for diagnostics but can be spoofed.

Protect the route even if it is intended to be called only by Vercel. A person or bot can discover and request a public path. If an attacker can trigger a costly task or send email, the endpoint is a security and billing risk.

## Design the task to be safe to run more than once

Distributed systems can repeat requests because of timeouts, retries by a caller, deployment changes, or an operator manually testing an endpoint. Vercel Cron Jobs documentation indicates failed invocations are not automatically retried. That still does not make “exactly once” safe to assume: the task can partially succeed and then be run again manually, or a downstream provider may retry its own request.

Make side effects idempotent: running the same task again should not duplicate the result. Examples:

- Mark rows with a `processedAt` timestamp and select only unprocessed records.
- Use a unique idempotency key when creating a payment or sending a provider-supported message.
- Make cleanup use a bounded condition such as `expiresAt < now` so repeating the delete is harmless.
- Record a job run with a unique scheduled window, and reject a duplicate window if that is correct for the task.

For large tables, process a bounded batch and store a cursor or checkpoint. A single function invocation has a maximum duration based on runtime and plan. A task that assumes it can process every row in one request may time out as data grows.

## Test and observe your cron route

Cron Jobs run against Production; do not wait for a production schedule to test your handler. Test the route locally using `vercel dev` or your framework server and a safe test secret. You can manually call the endpoint with an authorization header, but do not test against real recipients or production data until the operation is verified.

For example, from PowerShell with a locally configured test secret:

```powershell
$secret = $env:CRON_SECRET
Invoke-RestMethod -Method Get `
  -Uri 'http://localhost:3000/api/cron/cleanup' `
  -Headers @{ Authorization = "Bearer $secret" }
```

Never paste a real production secret into shared terminals, screenshots, or source files. Prefer local test data and a different secret from Production.

In the deployed handler, emit structured logs with the run start/end, run identifier or scheduled window, processed count, and safe error details. Avoid logging private record contents. Check the project's Runtime Logs and function metrics. Vercel cron requests include a cron user agent and an `x-vercel-cron-schedule` header, which can help identify the invocation and the expression that triggered it. These headers aid diagnosis; they do not replace authentication.

Check that deployment protection or WAF rules are not challenging or blocking the cron path. Confirm `vercel.json` is in the configured project root, the route exists in Production, the environment has `CRON_SECRET`, the expression is valid UTC, and the deployment completed successfully. A cron can be registered but fail at runtime due to route errors, database connectivity, function timeout, provider rate limits, or an accidental WAF rule.

## Choose Cron Jobs or the newer Schedules feature

Vercel's current documentation calls Cron Jobs a legacy feature and describes migration to Schedules, which adds timezone support, private-function and queue targets, and runtime schedule creation. Cron Jobs remain available and can be useful for existing projects, but new systems with timezone needs, private targets, dynamic schedules, or queued processing should compare Schedules and the corresponding workflow tools. The exact APIs and limits are actively evolving; use the current official docs for the project you are deploying.

Do not choose a more advanced scheduler just because it exists. For one daily cleanup, a protected cron endpoint may be sufficient. For customer-created reminders, a static `vercel.json` entry cannot represent each user's custom date; store schedules in a supported dynamic scheduler or use a queue/workflow system.

## Common mistakes

- **Expecting local time:** Cron expressions use UTC. Convert the intended time and account for daylight-saving shifts in the business location.
- **Leaving the route open:** Require `CRON_SECRET` or an appropriate supported access control.
- **Trusting the user agent alone:** Headers like user-agent are diagnostic, not authentication.
- **Assuming automatic retries:** Failed Cron Job invocations are not automatically retried. Plan monitoring and recovery.
- **Doing unbounded work:** Process a batch, checkpoint progress, or enqueue follow-up work.
- **Sending duplicate notifications:** Use an idempotency key or a durable “already sent” record.
- **Testing through Production:** Test with a local/Preview endpoint and non-production data first.
- **Ignoring feature migration:** Cron Jobs are documented as a legacy feature; evaluate Schedules for new capabilities and future migration.

## Exercises (with answers)

1. **What does `30 2 * * *` mean on Vercel?**
   **Answer:** Run at 02:30 UTC every day. Convert from the desired local time before deploying.

2. **Why must a cron endpoint still authenticate requests?**
   **Answer:** The URL is reachable like any HTTP route. Without authentication, anyone can trigger the task, potentially causing unwanted writes, emails, or cost.

3. **Your task sends a weekly invoice reminder. What should prevent duplicate emails if the route runs twice?**
   **Answer:** Record a unique reminder for the invoice and schedule window, or use an idempotency key supported by the email workflow. Check the record before sending and persist the result safely.

4. **A cleanup has 500,000 records and times out while processing. What should change?**
   **Answer:** Process bounded batches, use indexed filters, checkpoint progress, or enqueue records for durable workers instead of processing everything in one invocation.

5. **Why might a new application choose Schedules instead of Cron Jobs?**
   **Answer:** Current Vercel docs describe Cron Jobs as legacy and Schedules offer newer features such as timezone support, private or queue targets, and runtime-created schedules. Evaluate the current docs and needs.

## Challenge: schedule a safe nightly cleanup

Create a nightly job that deletes expired invitations. It should run at a specified UTC time, require authorization, delete only expired unaccepted invitations, report how many rows it handled, and be safe to execute twice. Add a plan for what to do if it fails.

### One possible solution

1. Define `/api/cron/cleanup-invitations` with a daily UTC cron expression in `vercel.json`, or evaluate the current Schedules feature if it better fits the project.
2. Add a random `CRON_SECRET` to the Production environment and reject requests without the expected bearer token.
3. Use a database operation constrained by `acceptedAt IS NULL AND expiresAt < now`, with a reasonable batch limit. Repeating the deletion is harmless because deleted rows no longer match.
4. Return a safe JSON summary such as `{ ok: true, deleted: 42 }` and log a run ID, duration, count, and errors without sensitive values.
5. Test in local/Preview with synthetic data, including missing secret, valid secret, non-expired invitations, and a repeated invocation.
6. Alert or inspect logs if the run fails. Because Cron Jobs do not automatically retry failed invocations, document a protected manual recovery procedure or use a durable queue/workflow for work that must be retried.

## Key takeaways

- A Vercel Cron Job makes a scheduled GET request to a Production route.
- Cron expressions use UTC; validate the schedule and current plan frequency limits.
- Protect the endpoint, make side effects idempotent, and keep each function run bounded.
- Failed Cron Job requests are not automatically retried; monitor and design recovery.
- Cron Jobs are a legacy feature in current documentation; compare Schedules for new projects.

## Official references

- [Vercel: Cron Jobs](https://vercel.com/docs/cron-jobs)
- [Vercel: Managing Cron Jobs](https://vercel.com/docs/cron-jobs/manage-cron-jobs)
- [Vercel: Cron Jobs usage and pricing](https://vercel.com/docs/cron-jobs/usage-and-pricing)
- [Vercel: Project configuration (`crons`)](https://vercel.com/docs/project-configuration/vercel-json)
- [Vercel: Schedules](https://vercel.com/docs/schedules)
- [Vercel: Background workers](https://vercel.com/docs/background-workers)
- [Vercel: Function logs](https://vercel.com/docs/observability/runtime-logs)
