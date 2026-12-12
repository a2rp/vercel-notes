# Git Settings, Deploy Hooks, and Webhooks

This chapter explains how a connected Git repository controls Vercel deployments, how to trigger a build from another system, and how to receive event notifications. These tools are related, but they solve different problems. A normal Git push changes source code; a Deploy Hook asks Vercel to rebuild a configured branch; a webhook sends an event from Vercel to an endpoint you operate.

## Learning goals

By the end, you will be able to:

- explain the relationship between a project and its connected Git repository;
- identify the production branch and understand branch-based Preview deployments;
- recognize when an ignored build step is useful and when it can hide needed changes;
- create and test a Deploy Hook without exposing its secret URL;
- distinguish a Deploy Hook from an outgoing Vercel webhook;
- design a webhook receiver that checks authenticity and safely handles repeated events.

## 1. Git integration is the normal deployment path

When you connect a GitHub, GitLab, or Bitbucket repository to a Vercel project, Vercel can build commits automatically. Usually, a push to a non-production branch creates a Preview deployment, while a push or merge to the configured production branch creates a Production deployment. The exact behavior depends on project settings, repository permissions, and any build-skipping rules.

For example, suppose `main` is the production branch and `feature/cart` is a work branch:

```text
feature/cart -- push --> Preview deployment
main         -- merge --> Production deployment
```

This gives a team a reviewable URL before a feature reaches production. Keep the Git branch and the Vercel Production Branch setting aligned. If your team changes its default branch from `master` to `main`, check Vercel’s production-branch setting too.

### Useful Git settings

Project Git settings may include the connected repository, production branch, branch tracking for environments, deployment behavior, and Deploy Hooks. The dashboard labels and available options can change, so consult the current [Git settings documentation](https://vercel.com/docs/project-configuration/git-settings) before making a production change.

An **Ignored Build Step** can tell Vercel to skip a build when a condition says the commit does not affect this project. This is especially useful in a monorepo: a change in `apps/docs` should not necessarily rebuild `apps/store`. It is also a source of confusing “why did nothing deploy?” incidents. The ignore command must return the status that means “skip” according to the current Vercel setting; test it with both a relevant and an unrelated change before depending on it.

Example idea for a monorepo check (illustrative only; confirm the exact command and exit-code behavior in your project settings):

```sh
# Check whether files under apps/store changed relative to the base commit.
git diff --quiet "$VERCEL_GIT_PREVIOUS_SHA" "$VERCEL_GIT_COMMIT_SHA" -- apps/store
```

Do not copy this blindly: first confirm the environment variables exist in your deployment context, handle an initial commit where a previous SHA may be absent, and verify which exit status Vercel interprets as “skip.” A simpler dashboard preset may be safer than a custom script.

## 2. When a Deploy Hook is useful

A **Deploy Hook** is a generated URL associated with a Vercel project, repository, and selected branch. Sending an HTTP request to it asks Vercel to trigger a deployment and rerun the Build Step. It is useful when a content system changes data outside Git, when a scheduled job needs a fresh build, or when an operator needs to trigger a rebuild without creating a source commit.

Create one from the project’s Settings, then Git, then Deploy Hooks. Give it a descriptive name such as `cms-content-main` and select the branch it should build. Vercel’s [Deploy Hooks guide](https://vercel.com/docs/deploy-hooks) currently documents GET or POST requests; a simple POST example is:

```sh
curl -X POST "$VERCEL_DEPLOY_HOOK_URL"
```

Store the URL in the CMS or scheduler’s secret settings. Do not place the real URL in a public repository, client-side JavaScript, screenshots, support tickets, or logs. The URL contains a unique secret identifier and anyone who obtains it may trigger a deployment. If it leaks, revoke it and create a replacement. A successful request means a deployment was queued; it does not prove that the build succeeded. Check the deployment’s build logs and final status.

Deploy Hooks do not carry a new source commit or arbitrary CMS content in the request body. They trigger a build of the configured branch. Your application still needs a reliable way to read the current content during build or runtime. Also check whether project configuration disables Git integration: Vercel documents that `github.enabled = false` prevents Deploy Hooks from triggering.

### Example: CMS publish notification

Imagine an editor publishes a blog post in a headless CMS. Configure the CMS to call the Deploy Hook after publication. The build then fetches the latest published posts and produces a new deployment. If the CMS retries the request, avoid creating a noisy deployment storm: use the CMS’s retry controls, debounce rapid updates where possible, and check Vercel’s current limits.

## 3. Outgoing Vercel webhooks

An **outgoing webhook** is the opposite direction. Vercel sends an HTTP POST to an endpoint that you control after a selected platform event, such as a deployment succeeding or failing. Your service might update a release dashboard, send a team notification, or synchronize a status to another system.

Vercel’s [webhook setup documentation](https://vercel.com/docs/webhooks) describes account-level webhooks and event choices. Availability can depend on plan and scope. A basic flow is:

1. Build a publicly reachable HTTPS endpoint in your service.
2. Select the relevant event types and project scope in Vercel.
3. Save the generated secret securely when Vercel displays it.
4. Verify each incoming request’s `x-vercel-signature` using the secret and the exact raw request body, following Vercel’s current verification instructions.
5. Only after verification, parse and process the event.

The request body is data from outside your application. Do not trust it merely because it claims to be a Vercel event. Reject invalid signatures, limit body size, and avoid logging secrets or sensitive payload fields. Return a successful response promptly when accepted; do slower work asynchronously if your service supports a queue.

Webhook delivery can be repeated. Make the handler **idempotent**: processing the same event twice should not create two release records or send duplicate high-impact actions. Store a processed event identifier and use it as a deduplication key. If your endpoint is temporarily unavailable, review Vercel’s current delivery and retry behavior instead of assuming every event will be retried indefinitely.

### Minimal receiver design (pseudocode)

```text
request = receive HTTPS POST
rawBody = read bytes exactly as received
if signature is invalid for rawBody and configured secret:
    return 401
event = parse JSON from rawBody
if event.id was already processed:
    return 200
enqueue event for background processing
record event.id as accepted
return 200
```

This is a design outline, not drop-in code. Use the official SDK or documented signature algorithm where available; raw-body handling differs by framework. Do not parse and re-serialize JSON before signature verification, because whitespace or key ordering can change the bytes being checked.

## 4. Deploy Hook versus webhook

| Tool | Direction | Main purpose | Example |
|---|---|---|---|
| Git integration | Git provider → Vercel | Build a commit automatically | Merge a pull request |
| Deploy Hook | External caller → Vercel | Ask Vercel to rebuild a chosen branch | CMS content changed |
| Vercel webhook | Vercel → your endpoint | Notify another system about a Vercel event | Deployment succeeded |

Pick the narrowest mechanism that matches the event. If source code changed, push through Git. If external content changed and a branch needs rebuilding, use a Deploy Hook. If another system needs to learn what happened to a deployment, use an outgoing webhook.

## 5. A safe rollout checklist

Before enabling automation, write down the trigger, target branch or projects, owner, secret storage location, expected result, and how to disable it. Test on a Preview project or non-production branch first. Confirm that a failed build is visible to the person who owns the integration. Rotate any leaked Deploy Hook URL or webhook secret immediately. Review the official docs because plan availability, quotas, settings names, and event behavior may change.

## Exercises and answers

Try each question before opening the answer.

1. A team merges application code into its production branch. Which mechanism should normally create the deployment?
2. A headless CMS publishes content that the app fetches during its build. Should the CMS create a Git commit just to trigger a rebuild, or can it use a Deploy Hook?
3. Your release dashboard needs to know when a Vercel deployment fails. Should it call a Deploy Hook or receive a Vercel webhook?
4. Why should a webhook receiver verify the signature against the raw body?
5. What should you do if a Deploy Hook URL appears in a public issue?

### Answers

1. The connected Git integration normally builds commits on the configured production branch.
2. A Deploy Hook is a suitable option if the CMS only needs to trigger a rebuild of the selected branch. Keep its URL secret, and ensure the build can retrieve the new content.
3. Configure an outgoing Vercel webhook to call the dashboard’s endpoint for the deployment-error event, subject to current plan and settings availability.
4. The signature authenticates the bytes Vercel signed. Parsing and re-serializing JSON can change those bytes and cause incorrect verification.
5. Revoke that hook and create a new one. Treat the old URL as compromised because possession can allow deployments to be triggered.

## Challenge: publish-and-report workflow

Design a workflow for a documentation site whose content is stored in a CMS. On publish, the CMS should trigger the production branch build. After deployment succeeds or fails, an internal release dashboard should receive the result. List the secrets, endpoints, and safety checks you need.

### Sample solution

1. Create a Deploy Hook tied to the documentation project’s production branch. Store the generated URL only in the CMS’s server-side secret configuration. The CMS calls it after a publish event and records the response for troubleshooting.
2. Configure an outgoing Vercel webhook for deployment success and deployment error events, scoped to the documentation project if available.
3. Expose an HTTPS receiver for the dashboard. Keep the Vercel webhook secret in a server-side secret manager, verify `x-vercel-signature` against the exact raw request bytes, reject invalid requests, and deduplicate by event ID.
4. Queue dashboard updates so a slow dashboard does not hold the webhook request open. Log event IDs and outcomes, but never log the Deploy Hook URL or webhook secret.
5. Test the flow on a Preview branch, test invalid signatures and duplicate deliveries, verify a failed build appears in the dashboard, and document how to revoke the hook and rotate the webhook secret.

## Official references

- [Deploying Git repositories with Vercel](https://vercel.com/docs/git)
- [Git settings](https://vercel.com/docs/project-configuration/git-settings)
- [Project settings and ignored build steps](https://vercel.com/docs/project-configuration/project-settings)
- [Creating and triggering Deploy Hooks](https://vercel.com/docs/deploy-hooks)
- [Setting up Vercel webhooks](https://vercel.com/docs/webhooks)
- [Webhook API reference](https://vercel.com/docs/webhooks/webhooks-api)
