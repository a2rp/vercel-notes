# Chapter 040: Vercel CLI Advanced Workflows and REST API

The Vercel CLI is useful for repeatable local and automated work: linking a directory to a project, synchronizing settings, running commands with environment variables, inspecting deployments, and deploying build output. The REST API is useful when an application or automation service needs to read or change Vercel resources programmatically. Both are powerful, so use explicit project scope, protect credentials, and understand what each command changes before running it.

## What you will learn

- select a team and project explicitly in scripts;
- distinguish `vercel env pull` from `vercel pull`;
- run local commands with remote environment values without writing them to a file;
- inspect deployments and promote an existing deployment;
- authenticate REST API calls safely and check rate-limit headers;
- design scripts that are repeatable, auditable, and safe to retry.

## 1. Be explicit about scope

An interactive terminal can remember a linked project or current team. A script should avoid relying on a developer's shell state. Vercel CLI supports team scope, project selection, environment variables such as `VERCEL_ORG_ID` and `VERCEL_PROJECT_ID`, and project linking through `.vercel/project.json`. In automation, set the intended team and project explicitly. The CLI documentation explains the precedence rules and token options in its [global options reference](https://vercel.com/docs/cli/global-options).

Example using CI environment variables:

```sh
export VERCEL_TOKEN="$CI_VERCEL_TOKEN"
export VERCEL_ORG_ID="$CI_VERCEL_ORG_ID"
export VERCEL_PROJECT_ID="$CI_VERCEL_PROJECT_ID"
vercel project inspect
```

Use your CI provider's protected secret store for the token. Do not put the token in a script committed to Git, paste it into a public issue, or print it for debugging. A token may provide broad access through its owner, so make it narrowly scoped and revoke it when no longer needed.

For a local project, `vercel link` can create or update the `.vercel` link. Review that file if you work across several projects: accidentally linking a production repository to the wrong Vercel project can make later commands confusing. A `.vercel` folder is local project metadata and normally should not be committed unless a deliberate team workflow requires it.

## 2. Environment commands: pull values or pull project settings

The similarly named commands serve different jobs:

- `vercel env pull` exports environment variables to a local file, commonly `.env.local`, for local development.
- `vercel pull` downloads project settings and environment values into the local `.vercel` directory so commands such as `vercel build` can use them.
- `vercel env run -- <command>` runs a command with values fetched from the linked project without writing those values into an environment file.

Examples:

```sh
# Put Development values in the usual local file.
vercel env pull .env.local

# Run tests using Preview values without creating another env file.
vercel env run --environment=preview -- npm test

# Prepare project configuration for a build.
vercel pull --yes --environment=preview
vercel build
```

Keep `.env.local` out of Git. `vercel env pull` can merge values into an existing file; that is convenient but means old local-only values can remain. After changing an environment variable in Vercel, pull again before assuming a local file is current. For build workflows, use the project settings pull command described in the current [CLI documentation](https://vercel.com/docs/cli).

## 3. Deployment inspection and promotion

The CLI includes commands to list or inspect projects and deployments, view logs, and promote or remove deployments. Use read-only inspection first when diagnosing a release:

```sh
vercel list
vercel inspect https://example-deployment.vercel.app
vercel logs https://example-deployment.vercel.app
```

Command names and flags can evolve, so use `vercel --help`, `vercel <command> --help`, and the current [CLI overview](https://vercel.com/docs/cli) for the installed version. Confirm the project, commit, and target environment before promotion or deletion. When a preview deployment has been fully checked and is the version intended for users, `vercel promote <deployment-id-or-url>` can promote an existing deployment according to current project behavior. A deployment URL is not by itself proof that the application has passed your release checks.

For a scripted workflow, capture command exit codes and deployment URLs. Fail the job if inspection or deployment fails. Avoid parsing human-formatted terminal output if the CLI offers a machine-readable option for the version you use; human output can change.

## 4. REST API foundations

The [Vercel REST API](https://vercel.com/docs/rest-api) is an HTTPS API rooted at `https://api.vercel.com`. A Vercel access token is sent in the `Authorization: Bearer ...` header. Team-owned resources may require an explicit `teamId` query parameter. Check the endpoint's current documentation for required IDs, permissions, request body, and response shape.

Illustrative request to list deployments (endpoint and query parameters should be checked against the current endpoint reference):

```sh
curl --fail-with-body \
  -H "Authorization: Bearer $VERCEL_TOKEN" \
  "https://api.vercel.com/v6/deployments?teamId=$VERCEL_TEAM_ID"
```

Do not include a real token in a saved command, shell history, browser URL, or public log. Prefer a secret environment variable managed by the operating system or CI. Avoid printing HTTP request headers when enabling verbose diagnostics.

### Handle errors and rate limits

An API response can fail because of invalid input, missing permissions, a missing resource, or a temporary service problem. Check the HTTP status and response body, but avoid writing sensitive fields into logs. Vercel documents rate-limit headers including `X-RateLimit-Limit`, `X-RateLimit-Remaining`, and `X-RateLimit-Reset`. When a request is rate limited, wait until the documented reset time and retry with backoff rather than sending a tight loop. Add a maximum retry count, and make writes safe to retry where possible.

Pagination is endpoint-specific. If an endpoint returns a cursor or pagination token, keep requesting pages until there is no next cursor; do not assume one response contains every resource. For automation that changes settings, record what was changed and check the resulting resource afterward.

## 5. CLI or REST API?

Choose the CLI for project-oriented workflows that resemble a developer's normal deploy process: pull settings, build, deploy, inspect, and promote. Choose the REST API when you need structured data inside a service, an internal dashboard, or a platform automation that manages many Vercel resources. Avoid reimplementing CLI behavior through raw API calls unless the API endpoint you need is documented and the extra control is valuable.

Both require careful authorization. A CLI token and an API bearer token are credentials. Give automation access only to the relevant team and project, store tokens in a secret manager, rotate compromised tokens, and log resource IDs rather than secrets.

## 6. Reliable automation pattern

For a deployment script, use this sequence:

1. Validate that the token, team ID, and project ID are present without printing their values.
2. Verify the intended Git commit and environment.
3. Pull the correct project configuration.
4. Run checks before any production-changing command.
5. Deploy or promote once, then record the resulting deployment identifier.
6. Inspect the resulting status and fail clearly if it is not ready.
7. Make retries deliberate. A retry must not accidentally create duplicate side effects or promote a stale deployment.

For an API integration, the analogous pattern is validate request, authenticate with minimum scope, make a documented request, handle status and rate-limit headers, record an audit event, and verify the resulting state. The platform's limits and endpoints change over time, so keep official references close to scripts and revisit them when upgrading the CLI.

## Exercises and answers

1. You want a local `.env.local` file for development. Which command is intended for this?
2. A script should run `npm test` with Preview environment values without writing secrets to disk. Which CLI command pattern fits?
3. Your automation runs from different folders and teams. How can you avoid depending on a developer's current project selection?
4. A REST API request returns a rate-limit response and `X-RateLimit-Reset`. What should the script do?
5. Why should a deployment script inspect the result after a deploy or promotion?

### Answers

1. `vercel env pull .env.local` exports environment values to the local file. Keep that file out of Git.
2. Use `vercel env run --environment=preview -- npm test`, after linking or explicitly selecting the correct project and team.
3. Set the team and project explicitly, for example with `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID`, a deliberate `--project`/`--scope`, or an intentional `.vercel` project link. Do not silently rely on ambient shell state.
4. Stop sending requests, wait until the reset time, and retry with bounded backoff. Respect the API's documented rate limits.
5. A command returning a URL or accepting a promotion request does not prove that the deployment reached the expected state. Inspection catches failures and gives the pipeline a reliable result to report.

## Challenge: deployment status notifier

Design a small automation that runs after deployment, checks its state, and posts a message to an internal status service. State which tool you would choose, how credentials are stored, how you handle a temporary API failure, and what information is safe to log.

### Sample solution

Use the Vercel CLI to deploy and obtain the deployment identifier, then use the REST API if the notifier needs structured deployment fields. Store a narrowly scoped Vercel token and the status service credential in the CI provider's secret store. Read the deployment state, check the HTTP result, and retry temporary failures with exponential backoff and a maximum attempt count while honoring rate-limit headers. Log the commit SHA, deployment ID, event outcome, and retry count. Never log either credential or full authorization headers. Make the status update idempotent using the deployment ID so reruns do not create duplicate notifications.

## Official references

- [Vercel CLI overview](https://vercel.com/docs/cli)
- [Vercel CLI global options](https://vercel.com/docs/cli/global-options)
- [Vercel CLI environment commands](https://vercel.com/docs/cli/env)
- [Vercel CLI deploy](https://vercel.com/docs/cli/deploy)
- [Vercel REST API](https://vercel.com/docs/rest-api)
- [Vercel REST API endpoints](https://vercel.com/docs/rest-api)
