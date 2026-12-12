# Chapter 033: Logs, Tracing, and Observability

## What you will learn

Observability helps you understand what a deployed application is doing when you cannot see its internal state directly. This chapter explains Vercel runtime logs, structured application logs, request traces, dashboards, and Drains. You will learn which tool answers which question, how to add useful context without leaking secrets, and how to investigate a slow or failing request from its symptom to the dependency causing it.

## Three useful signals

Observability commonly uses three complementary signals:

- **Logs** are timestamped records of events or errors. They answer, “What did the application report?”
- **Metrics** summarize behavior over time, such as request count, error rate, and latency percentiles. They answer, “How often, how long, and how many?”
- **Traces** show the path of one request through multiple components. They answer, “Where did this request spend its time or fail?”

For example, a user reports that checkout failed. A metric may show an increase in checkout errors. A log entry can identify the request and safe error code. A trace can show that the database returned quickly but the payment provider took several seconds and timed out.

## Runtime logs in Vercel

Vercel Runtime Logs include output from Functions and Routing Middleware. From a project dashboard, open Logs, select a time range and deployment, then filter by route, method, status, level, or request. Logs are shown in near real time and grouped by request where supported. Build logs are a separate view tied to deployment builds; use them for dependency installation, compilation, and build errors.

Functions support the `console` API:

```ts
export async function GET(request: Request) {
  const requestId = crypto.randomUUID();
  const startedAt = performance.now();

  try {
    const result = await loadPublicCatalog();
    console.info("catalog_loaded", {
      requestId,
      itemCount: result.length,
      durationMs: Math.round(performance.now() - startedAt),
    });
    return Response.json(result, {
      headers: { "x-request-id": requestId },
    });
  } catch (error) {
    console.error("catalog_load_failed", {
      requestId,
      errorType: error instanceof Error ? error.name : "UnknownError",
    });
    return Response.json(
      { error: "Catalog unavailable", requestId },
      { status: 500, headers: { "x-request-id": requestId } },
    );
  }
}
```

This example emits a safe error type and a request ID. Avoid logging full request bodies, authorization headers, passwords, access tokens, payment data, or personal details that are not required for diagnosis. Error messages from third-party libraries can sometimes include URLs or identifiers; inspect what you log.

## Prefer structured, useful log fields

Use stable event names and fields that can be searched. A log like “something broke” is hard to filter. A structured event such as `payment_provider_timeout` with `requestId`, `route`, `provider`, and `durationMs` is more actionable. Use a request or job ID to connect related logs across functions. Keep field names consistent across code.

Choose log levels intentionally:

- `info`: meaningful successful milestones, usually not every line of a hot loop.
- `warn`: an unexpected condition handled safely, such as using a fallback.
- `error`: a failed operation requiring investigation.
- `debug`: temporary or detailed diagnostics; avoid creating excessive production volume.

Logs have size and retention limits. Current Vercel documentation describes per-request line and payload limits and retention that varies by plan or add-on. Do not treat dashboard logs as an unlimited permanent archive. Review current limits before relying on a retention period for compliance or incident response.

## Request IDs and correlation

Assign or preserve a request ID early in the request lifecycle and include it in application logs and error responses when safe. If a trusted upstream provides a request identifier, validate how it is generated before treating it as trustworthy. Do not use a user-supplied arbitrary ID as a security credential.

For a multi-step process, pass a correlation ID in the queue payload or workflow context. This helps find related logs for the producer and consumer. Avoid using personally identifying data as the correlation ID. For queue messages, include stable business IDs only when needed and ensure logs do not expose private content.

## Tracing: follow one request across boundaries

A trace is a collection of spans. A span describes one unit of work and its duration, such as routing, a function invocation, a database query, or an outbound HTTP call. Vercel can automatically instrument parts of the infrastructure and outbound fetch calls when tracing is configured. Session Tracing through the Vercel Toolbar can capture a trace for a specific browser session. For broader application instrumentation, Vercel supports OpenTelemetry through the `@vercel/otel` package and custom spans.

Conceptually, a trace may look like:

```text
HTTP request (total 900 ms)
├─ Vercel routing (12 ms)
├─ Function: GET /api/products (80 ms)
│  ├─ Database query (35 ms)
│  └─ Inventory API fetch (710 ms)  ← likely bottleneck
└─ Response transfer (remaining time)
```

The example points to the inventory API as the largest visible span. It is a place to investigate, not proof by itself: check multiple traces, errors, and whether the span includes retries or network delay.

For a controlled debugging session, reproduce the route, enable Session Tracing as documented, and inspect the resulting spans. For ongoing collection and custom instrumentation, configure the supported OpenTelemetry setup for your framework and runtime. Do not assume a local trace export automatically appears in Vercel's dashboard; follow the current connection and sampling setup.

## Observability views and external APIs

Vercel Observability can show request volume, function duration, errors, and external API performance. Use the date range and route filters to narrow a broad symptom. If a function is slow, compare its own execution with the time spent in outbound calls. A function that waits 700 ms for a remote API may not need more memory; the real fix could be a faster provider, parallel requests, a timeout, or caching safe public data.

Use percentiles such as p75 or p95 rather than relying only on averages. An average of 100 ms can hide a tail where a small set of users waits several seconds. Compare the same route and environment before and after a deployment. A new release, provider incident, traffic increase, or cache miss pattern can change performance.

## Drains for longer retention and external tools

Drains forward selected observability data to an external destination such as an HTTP endpoint or supported integration. Depending on the current product and plan, data types can include logs, traces, analytics, and performance data. Drains are useful when a team needs centralized dashboards, alerting, longer retention, or correlation with systems outside Vercel.

Before creating a drain, decide which data you need, destination format, sampling, retention, access controls, and cost. Protect destination credentials. Apply data minimization to logs before exporting them; forwarding logs does not make unsafe log content safe. Vercel's current documentation lists Drains availability and plan requirements, so check the current plan details before designing around them.

## A practical incident investigation

Suppose `/api/search` began returning 500 responses:

1. Open Runtime Logs and filter Production by path, status, and time range.
2. Find a request ID and inspect the associated structured error fields.
3. Open the corresponding trace if available; compare function time with database and external API spans.
4. Compare the failure start time with the last deployment and provider status.
5. Reproduce with sanitized input in Preview or locally.
6. Fix the underlying issue, deploy, then verify error rate and latency return to normal.
7. Write a short incident note and add a regression test or alert if appropriate.

Avoid changing memory, regions, and code all at once. A controlled diagnosis makes the fix more reliable.

## Common mistakes

- **Logging secrets to “debug” an auth error:** Redact before logging; use a request ID and safe error category.
- **One huge log line per request:** Log actionable milestones and summaries; respect platform limits.
- **No correlation ID:** Make it possible to join logs from one request or job.
- **Assuming a trace tells the whole story:** Use multiple samples and examine context and errors.
- **Using averages only:** Check percentiles and separate slow routes or user groups.
- **Expecting dashboard logs to last forever:** Check plan retention and configure a drain if longer retention is needed.
- **Exporting sensitive logs unchanged:** Apply access controls, redaction, and data minimization before forwarding.

## Exercises (with answers)

1. **An API route returns 500, but you do not know if the database or a third-party API caused it. Which signal should you inspect?**
   **Answer:** Start with logs to find the error and request ID, then use a trace to compare the database and outbound API spans for that request.

2. **Why should a log use `requestId` instead of the user's email as its correlation field?**
   **Answer:** A request ID provides correlation without exposing personal information and can be returned safely to help support find the request.

3. **The average latency is 120 ms, but some users see five-second delays. What metric view may help?**
   **Answer:** Inspect p95/p99 latency and segment by route, region, or runtime as available; averages can hide tail latency.

4. **What should you check before sending logs to a third-party drain?**
   **Answer:** Review sensitive fields, destination access, retention, sampling, format, plan availability, and cost. Redact secrets and unnecessary personal data.

5. **A single trace shows one provider call taking 800 ms. Is that enough evidence to rewrite the integration?**
   **Answer:** No. Compare multiple traces and requests, check provider errors and network conditions, then reproduce and measure a targeted change.

## Challenge: instrument a checkout request

Add useful logs and a trace-friendly correlation ID to a checkout route that validates a cart, reads inventory, and calls a payment provider. Your logs must help diagnose slow provider calls and duplicate requests without recording sensitive payment information.

### One possible solution

1. Generate or validate a request ID at the route boundary and include it in response headers.
2. Log `checkout_started` with route, request ID, cart item count, and a non-sensitive internal order ID if needed.
3. Add measured spans around inventory lookup and payment-provider calls, using OpenTelemetry where configured.
4. Log provider name, duration, safe outcome code, and idempotency-key presence. Never log a card number, CVV, auth token, or full payment request.
5. Use a provider idempotency key derived from the internal order/payment attempt so client retries do not create duplicate charges.
6. On error, return a generic message plus request ID, record a safe error category, and retain the stack only in an access-controlled environment if appropriate.
7. Use Observability to compare p95 duration and errors before and after changes; configure a drain if the team needs longer retention or external alerting.

## Key takeaways

- Logs record events, metrics show aggregate patterns, and traces follow individual requests.
- Use structured log fields, request IDs, and safe error categories; never log secrets.
- Vercel Runtime Logs help inspect Functions and Routing Middleware; Build Logs diagnose build-time failures.
- Traces and external-call timing help locate latency across services.
- Retention and Drains depend on current product settings and plans; verify limits and minimize exported data.

## Official references

- [Vercel: Runtime Logs](https://vercel.com/docs/logs/runtime)
- [Vercel: Function Logs](https://vercel.com/docs/functions/logs)
- [Vercel: Observability](https://vercel.com/docs/observability)
- [Vercel: Tracing](https://vercel.com/docs/tracing)
- [Vercel: Debug slow functions](https://vercel.com/docs/functions/debug-slow-functions)
- [Vercel: Drains](https://vercel.com/docs/drains)
- [Vercel: Using Drains](https://vercel.com/docs/drains/using-drains)
- [Vercel: OpenTelemetry](https://vercel.com/docs/tracing/otel)
