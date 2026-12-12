# Chapter 047: Glossary and Command Reference

Use this chapter as a quick reference while working through the course. Definitions are written for learners and may simplify platform terms. Vercel features, CLI flags, plan access, and limits can change, so use the linked official documentation and the installed command's `--help` output before relying on a command in production.

## Core Vercel terms

| Term | Beginner-friendly meaning |
|---|---|
| Account | A Vercel identity used to sign in and manage personal or team resources. |
| Alias | A stable domain or URL mapped to a deployment. A Production domain is commonly assigned to the current production deployment. |
| Build | The process that turns source code and configuration into deployable output. |
| Build cache | Reusable build data that can make later builds faster when the relevant inputs have not changed. |
| Build Output API | The format used to describe Vercel build artifacts and their routes, functions, and assets. |
| CDN | A distributed network that can serve content near users and cache eligible responses. |
| Deployment | A built version of an application, usually with a unique URL and a status. |
| Deployment Check | A condition or test associated with a deployment that can be used to decide whether release should proceed. |
| Deployment Protection | Settings that restrict who can access a deployment, such as authentication or other protection methods. |
| Deploy Hook | A secret URL that triggers a build/deployment of a selected branch when requested. Keep it private. |
| Edge Config | A globally distributed, low-latency configuration store for data such as feature flags. |
| Environment | A context such as Development, Preview, Production, or a configured custom environment. |
| Environment variable | A named value made available during build or runtime. Some values are secrets and must not be exposed to browser code. |
| Framework preset | Vercel's framework-specific defaults for build and output settings. |
| Function | Server-side code invoked to handle a request or task. |
| Git integration | A connection that can create deployments from commits and pull requests in a supported provider. |
| ISR | Incremental Static Regeneration, a framework capability for regenerating static content after a configured interval or event. |
| Middleware / Routing Middleware | Code that runs in the request path to apply routing or other supported request logic. Runtime and naming evolve; consult current docs. |
| Monorepo | One repository containing multiple apps or packages. Vercel projects may need distinct root directories. |
| Preview deployment | A non-production deployment used to inspect a change before release. |
| Production branch | The Git branch configured to create or update Production deployments. Often `main`, but it can be different. |
| Production deployment | A deployment assigned to serve the project's production domains. |
| Project | A Vercel resource containing settings and deployments for an application. |
| Region | A geographic location where certain compute or data resources run. |
| Rewrite | A routing rule that fetches a different destination while keeping the browser's visible URL. |
| Rollback | Restoring a previous eligible deployment to production. This may not reverse database or external side effects. |
| Runtime log | Output from deployed application code handling requests, distinct from build logs. |
| Team | A shared Vercel scope for people, projects, permissions, and billing. |
| Webhook | An HTTP event notification sent to a receiver when a configured event occurs. Validate its signature. |
| `vercel.json` | Optional project configuration file for supported Vercel settings. Invalid configuration can prevent deployments. |

For a broader and current platform glossary, see [Vercel's official glossary](https://vercel.com/docs/glossary).

## Environment quick guide

| Context | Typical purpose | Typical source |
|---|---|---|
| Development | Build and test on a developer's machine | Local settings and Development variables |
| Preview | Review branch or pull-request changes | Non-production branches and Preview variables |
| Production | Serve the live application | Configured production branch or production release workflow |
| Custom environment | Separate a workflow such as staging, if configured | Project-specific environment configuration |

Names, availability, and behavior can differ by project. A Preview deployment is not automatically safe for sensitive test data; use suitable credentials and access protection.

## Common CLI command patterns

The examples below are quick reminders, not a complete command specification. Some commands prompt interactively, and flags can change between CLI versions. Check `vercel --help` and the specific command's help first.

| Task | Example command | Reminder |
|---|---|---|
| Sign in | `vercel login` | Use the approved account and team. |
| Link a directory | `vercel link` | Confirm the right project before linking. |
| Pull project settings | `vercel pull --environment=preview` | Used to prepare local `.vercel` settings for CLI build workflows. |
| Export environment values | `vercel env pull .env.local` | Keep the resulting file out of Git. |
| Run with remote values | `vercel env run --environment=preview -- npm test` | `--` separates Vercel flags from the command. |
| Start local Vercel development | `vercel dev` | Useful for testing platform-like local behavior. |
| Build locally | `vercel build` | Produces Vercel build output for supported workflows. |
| Create a deployment | `vercel deploy` | Usually creates a Preview deployment unless production options are used. |
| Deploy to Production | `vercel deploy --prod` | Confirm branch, environment, and intended project first. |
| Deploy prebuilt output | `vercel deploy --prebuilt` | Uses existing `.vercel/output`; note build-environment differences. |
| List deployments | `vercel list` | Review current CLI options for filtering. |
| Inspect a deployment | `vercel inspect <url-or-id>` | Identifies status and deployment details. |
| View build logs | `vercel inspect <url-or-id> --logs` | Build output is separate from runtime logs. |
| View runtime logs | `vercel logs --deployment <id-or-url>` | Filter to the deployment and relevant time when possible. |
| Promote a deployment | `vercel promote <url-or-id>` | Promotion may rebuild depending on deployment type and workflow. |
| Roll back | `vercel rollback` | Confirm eligibility and understand the effect on automatic production assignment. |
| Manage project variables | `vercel env --help` | Commands can add, list, update, remove, pull, or run with values. |
| Explore integrations | `vercel integration discover` | Verify project/team scope before provisioning resources. |

The [CLI overview](https://vercel.com/docs/cli) and the command-specific references are authoritative for current syntax.

## Short troubleshooting vocabulary

- **Build error:** the framework or Vercel build command could not produce output. Start with the earliest meaningful build-log error.
- **Runtime error:** deployed code failed while serving a request. Inspect runtime logs and the corresponding request.
- **404:** the requested path or resource was not found. Check framework routes, rewrites, casing, and deployment output.
- **500:** server-side code or a dependency failed. Check runtime logs, configuration, and upstream services.
- **Ignored build:** a configured rule deliberately skipped a deployment build. Confirm that the changed files did not require a rebuild.
- **Not Ready:** a deployment may still be building, may have failed, or may be blocked. Inspect the exact deployment status rather than guessing.
- **DNS mismatch:** a domain resolves or is assigned differently than expected. Check Vercel domain status and current DNS instructions.
- **Stale environment value:** a variable changed after a deployment was created. New deployments generally receive updated configuration; old deployments do not magically rebuild.

## Exercises and answers

1. What is the difference between a Preview deployment and a Production deployment?
2. Which term describes a request handler that runs on the server?
3. You need a local `.env.local` file. Is `vercel pull` or `vercel env pull` the more direct command?
4. What is the difference between a Deploy Hook and a webhook?
5. A deployment rollback fixed the application but the database still has changed records. Why?

### Answers

1. A Preview is used to review non-production changes; a Production deployment is assigned to serve the live production domains.
2. A Function. The exact execution model depends on the framework and runtime.
3. `vercel env pull` exports environment variables into a local file. `vercel pull` prepares project settings and environment information for CLI build workflows.
4. A Deploy Hook is an incoming request to Vercel that triggers a build. A webhook is an event notification sent from Vercel to another service's receiver.
5. Deployment rollback changes the application version serving traffic; it does not automatically reverse database writes or other external side effects.

## Challenge: translate a deployment message

A teammate writes: “The Preview alias is ready, but our edge function returned a 500; we rolled back the production deployment.” Translate the message into plain language and list two follow-up questions.

### Sample solution

Plain-language version: “The review version has a URL that can be shared. Code handling requests near the network edge failed with a server error. The team switched live traffic back to an earlier eligible version.” Follow-up questions: Which deployment ID and request path produced the 500? Did the failure come from application code, configuration, or an external service? Was any persistent data changed that the rollback does not undo?

## Official references

- [Vercel glossary](https://vercel.com/docs/glossary)
- [Vercel CLI overview](https://vercel.com/docs/cli)
- [CLI environment commands](https://vercel.com/docs/cli/env)
- [Vercel environments](https://vercel.com/docs/deployments/environments)
- [Vercel deployment guide](https://vercel.com/docs/deployments)
