# Chapter 043: Troubleshooting Builds, Routes, and Deployments

When a Vercel site fails, “deployment is broken” is too vague to be a useful diagnosis. First identify which layer failed: the deployment never started, the build failed, a route returned the wrong response, a function failed at runtime, or a domain did not point to the expected deployment. This chapter gives you a repeatable method to narrow the problem and fix its cause instead of repeatedly redeploying without evidence.

## Learning goals

You will learn to classify deployment failures, find the relevant Vercel logs, reproduce a build locally, diagnose common routing and environment problems, and verify that a fix reached the intended deployment.

## 1. Start by classifying the failure

Use the visible symptom to choose the first place to investigate:

| Symptom | First place to check |
|---|---|
| No deployment exists after a push | Git connection, branch rules, ignored build step, permissions |
| Deployment is marked Error during build | Build logs, framework command, dependencies, environment |
| Deployment is Ready but a URL is wrong | Routes, rewrites, redirects, base path, asset paths |
| Page loads but an API request fails | Runtime logs, request parsing, function configuration, downstream service |
| Preview works but production fails | Environment-specific variables, production branch, domain assignment |
| Custom domain shows another site or certificate issue | Domain assignment, DNS, deployment status |

This classification prevents a common mistake: changing application code when the failure is actually a Git permission or DNS configuration issue.

## 2. Read build logs from the first useful error

Vercel's [build troubleshooting guide](https://vercel.com/docs/deployments/troubleshoot-a-build) recommends inspecting the deployment's Build Logs. Start at the first meaningful error, then read the surrounding lines. The final message, such as `command exited with 1`, often only says that a previous command failed; it may not identify the cause.

Look for clues such as:

- a package that cannot be installed;
- a missing build script;
- a file path that differs by capitalization;
- a required environment variable that is absent;
- a type check or lint rule that fails only in the production build;
- a framework or runtime version mismatch;
- an invalid project configuration.

If no build logs exist, the build may not have started. Check the deployment's displayed error and investigate prerequisites such as invalid configuration, ignored build steps, branch tracking, and commit author permissions. The official guide notes that some pre-build failures are shown in the UI without a Building log.

### Reproduce locally

Run the same install and build commands locally, using the correct package manager and lockfile:

```sh
npm ci
npm run build
```

For pnpm, Yarn, or another package manager, use the project’s own locked install command. A local success is useful evidence but not proof that the deployment will succeed: the Node version, operating system, environment variables, working directory, and installed dependency cache may differ.

## 3. Check project configuration in a controlled order

Verify configuration in this order so that you do not change several variables at once:

1. **Repository and branch:** Did the expected commit arrive? Is the project tracking the branch you pushed?
2. **Root directory:** In a monorepo, does Vercel build the directory containing the correct package manifest?
3. **Framework and commands:** Is the framework preset correct? Do install, build, and output settings match the repository?
4. **Runtime versions:** Does the project use the expected Node or package manager version?
5. **Environment:** Is every required variable defined for the current environment, with the right spelling and scope?
6. **Configuration file:** Is `vercel.json` valid and consistent with dashboard settings?
7. **Dependencies and source:** Are dependencies installed from the committed lockfile? Are imports and file names correct for a case-sensitive build environment?

Do not “fix” a missing production secret by copying a sensitive production value into Preview. Instead, decide which environment needs the value and configure a suitable test credential for non-production.

## 4. Routes, rewrites, and static files

When the build succeeds but a route behaves incorrectly, inspect the URL path, framework routing rules, and any Vercel rewrites or redirects. Check whether the rule is ordered before or after another matching rule, whether the destination path is correct, and whether a trailing slash or base path changes the result.

For missing assets, verify that:

- the file exists in the expected public/output directory;
- the requested URL matches capitalization exactly;
- a rewrite is not sending asset requests to the application shell;
- the framework’s base path or asset prefix is consistent;
- the file was included in the deployed output.

Use the deployment’s Resources or Source views when available to inspect what the build produced. Vercel documents these deployment views in its [build troubleshooting guide](https://vercel.com/docs/deployments/troubleshoot-a-build). A successful build does not prove that every expected file was emitted.

## 5. Runtime errors and external dependencies

Build logs show build-time behavior. Runtime logs help diagnose application requests after deployment. If an API route returns an error, capture the route, request method, status code, and a request ID or timestamp. Then inspect the runtime log for the matching invocation. Avoid logging passwords, access tokens, full sensitive payloads, or private customer data.

Check whether the failure is inside your code or at a downstream service. For example, a database timeout may come from a missing variable, an unreachable database, exhausted connections, or a provider outage. Compare Preview and Production configuration without exposing secret values. Add a useful error message and a bounded timeout; do not return raw stack traces to public users.

## 6. Domains and deployment state

A deployment can be Ready while a custom domain points somewhere else. Confirm which deployment owns the domain, whether the domain is assigned to the correct project, and whether DNS records match Vercel's current instructions. DNS changes may take time to propagate. Check the Vercel domain status and certificate state rather than repeatedly editing records without measuring the result.

If the deployment is still building or is not Ready, a URL may show an intermediate error. Use the deployment status and logs to tell the difference between an unfinished build and a broken runtime. Vercel's [error reference](https://vercel.com/docs/errors) describes platform and application error codes; use the exact error code when searching official help.

## 7. A repeatable troubleshooting loop

Use this loop for each incident:

1. Record the deployment URL or ID, commit SHA, environment, time, and visible symptom.
2. Classify the failure layer before changing anything.
3. Read the earliest useful error and identify one likely cause.
4. Reproduce locally or in a safe Preview when possible.
5. Change one cause at a time and keep the fix in version control.
6. Deploy again and verify the relevant route, API call, or domain.
7. Add a regression test, checklist item, or runbook note if the issue is likely to recur.

This preserves evidence and makes rollback possible. Avoid deleting a failed deployment before you have captured its logs and commit details.

## Exercises and answers

1. A push creates no Vercel deployment at all. Name two things to check before changing application code.
2. The last log line says `build command exited with 1`. Where should you look next?
3. A route returns 404 in production, but the deployment is Ready. Name three route-related checks.
4. Preview works but Production's API route cannot connect to the database. What should you compare?
5. Why should you record the commit SHA and deployment ID during troubleshooting?

### Answers

1. Check whether the repository connection and branch tracking are correct, whether an ignored build step skipped the build, and whether commit-author permissions allow the deployment.
2. Read earlier lines for the first meaningful error; the final line usually reports the command's failure rather than its cause.
3. Check the framework route path, rewrite/redirect order and destination, trailing slash or base path, and exact file-name capitalization. Any three are valid.
4. Compare Production and Preview variable presence, names, target environments, database endpoint access, and network/connection behavior without revealing secret values.
5. They identify the exact source and deployment being debugged, prevent confusion with a newer build, and make the fix and rollback traceable.

## Challenge: diagnose a broken production route

The build is Ready. The homepage loads, but `/api/orders` returns 500 in Production and works in Preview. Write a diagnostic plan and propose a safe fix process.

### Sample solution

Record the production deployment URL, deployment ID, commit SHA, request time, method, status, and request identifier. Inspect the matching runtime log, not only the build log. Compare the Production and Preview environment-variable names and whether the production database endpoint is reachable; do not print or copy the credentials. Check whether production has the expected database schema and whether the function's connection limits or timeout explain the failure. Reproduce with a safe test request, fix one cause, run tests, and deploy a new Preview or controlled production change. Verify the same endpoint and a representative order flow. Add a test or monitoring alert, and preserve the failing deployment's details until the incident is understood.

## Official references

- [Troubleshooting build errors](https://vercel.com/docs/deployments/troubleshoot-a-build)
- [Accessing build logs](https://vercel.com/docs/deployments/logs)
- [Deployment overview and inspection](https://vercel.com/docs/deployments)
- [Vercel error codes](https://vercel.com/docs/errors)
- [Vercel CLI inspect](https://vercel.com/docs/cli/inspect)
