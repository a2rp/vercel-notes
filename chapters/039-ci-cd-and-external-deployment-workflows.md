# Chapter 039: CI/CD and External Deployment Workflows

This chapter shows how a continuous-integration (CI) service can test a project and optionally deploy it to Vercel. For many projects, Vercel's built-in Git integration is already the simplest CI/CD system: commits and pull requests create deployments automatically. An external pipeline is useful when you need custom checks, a self-hosted Git provider, a monorepo orchestrator, or a controlled release process.

## Learning goals

After this chapter, you can explain the difference between CI and CD, choose between native Git deployments and external CI, use the Vercel CLI build-and-prebuilt flow, store credentials safely, and design separate Preview and Production jobs.

## 1. CI and CD in everyday words

**Continuous integration** means that code changes are checked automatically: install dependencies, lint, test, and build. **Continuous delivery/deployment** adds the steps that make a verified version available to testers or users. A pipeline is the repeatable sequence connecting these steps.

```text
push or pull request
        ↓
install → lint → test → build
        ↓
preview deployment or production release
```

Vercel's Git integration already provides a deployment for supported Git providers. A pull request can receive a Preview URL, while changes reaching the configured production branch can create a Production deployment. Add a separate CI provider only when its additional checks or control are useful. Running two independent deploy systems on every push can create duplicate builds, confusing commit statuses, and unnecessary usage.

## 2. Choose the workflow that fits

Use **Vercel Git integration** when your provider is supported and the standard branch-to-Preview / production-branch-to-Production flow is enough. Let another CI system run tests if needed, and use deployment checks or required status checks to prevent unverified changes from reaching the production branch.

Use **external CI with the Vercel CLI** when you need full control over the pipeline, use a provider not covered by the built-in Git integration, or must build in a controlled environment. The general prebuilt workflow is:

1. Check out the commit in CI.
2. Install dependencies using the lockfile.
3. Run linting and tests.
4. Install a pinned or intentionally managed Vercel CLI version.
5. Pull the correct project settings and environment for Preview or Production.
6. Run `vercel build` in the CI worker.
7. If all checks pass, upload the output with `vercel deploy --prebuilt`.

Vercel's official [Build](https://vercel.com/docs/cli/build) and [Deploy](https://vercel.com/docs/cli/deploy) guides explain this flow. `vercel build` writes Build Output API artifacts under `.vercel/output`; `vercel deploy --prebuilt` uploads those artifacts instead of asking Vercel to build source again. The prebuilt option has important environment-variable behavior: Vercel system variables that would exist during a Vercel-side build are not automatically present in the external build. If the framework needs those values at build time, use Git-based deployment or explicitly provide the approved variables to the build process. Never print secret values in job logs.

## 3. Project linking and environment selection

CI must know which Vercel team and project it is operating on. A typical setup uses a project ID and team ID stored as protected CI secrets, plus a Vercel token with only the access needed for deployment. The `.vercel/project.json` file produced by linking contains project metadata; do not treat it as a replacement for authentication.

Pull settings for the intended environment before building. Typical CLI commands include:

```sh
vercel pull --yes --environment=preview --token="$VERCEL_TOKEN"
vercel build --token="$VERCEL_TOKEN"
vercel deploy --prebuilt --token="$VERCEL_TOKEN"
```

Production commonly uses `--environment=production` for `vercel pull` and `vercel build --prod`, followed by `vercel deploy --prebuilt --prod`. Confirm the current command options with `vercel --help` and official CLI documentation before putting them into a long-lived pipeline. A Preview job should not accidentally use production credentials or promote to production.

Environment selection is more than a command-line flag. Check that:

- the workflow triggers Preview jobs for intended branches and pull requests;
- production deployment runs only after the protected production branch is updated;
- the correct Vercel project is selected for each job;
- build-time variables match the chosen environment;
- the deployment identity has minimal permissions;
- secrets are unavailable to untrusted fork pull requests unless the CI provider explicitly guarantees safe handling.

## 4. Illustrative pipeline structure

This YAML is a provider-neutral outline, not a copy-paste workflow. Adapt the syntax and permissions to your CI platform, pin actions according to your organization's policy, and use that provider's secure secret store.

```yaml
name: verify-and-deploy
on:
  pull_request:
  push:
    branches: [main]

jobs:
  verify:
    steps:
      - checkout the exact commit
      - install the runtime and locked dependencies
      - run lint and unit tests
      - run the production build check

  deploy-preview:
    if: pull_request
    needs: verify
    steps:
      - pull Vercel Preview configuration
      - vercel build
      - vercel deploy --prebuilt

  deploy-production:
    if: push to main
    needs: verify
    environment: production
    steps:
      - pull Vercel Production configuration
      - vercel build --prod
      - vercel deploy --prebuilt --prod
```

Many real pipelines need separate checkouts or artifact transfer between jobs. Keep build and deployment tied to the same commit. If one job builds the artifact and another deploys it, upload the exact `.vercel/output` artifact from the successful build and verify its provenance; do not rebuild different source after tests have passed.

## 5. Secrets and least privilege

Create a Vercel token for automation and keep it in the CI provider's encrypted secret store. Scope the token and project access as narrowly as the platform allows. Do not put tokens into YAML, shell scripts committed to the repository, URLs, test fixtures, or console output. Masking is useful, but it is not a reason to deliberately print secrets.

Forked pull requests are a common hazard: an untrusted change can alter workflow code and try to read any secret supplied to the job. Run tests that need no secrets for fork contributions, and keep deployment jobs restricted to trusted branches or explicitly approved environments. Rotate a token if it may have appeared in logs, artifacts, or a public commit.

## 6. Avoid duplicate or unsafe deployments

If Git integration and an external pipeline both deploy the same commit, decide which system owns deployment. One common arrangement is Vercel Git integration for Preview URLs and external CI for tests; another is external CI as the sole deploy path. If using only external CI, confirm repository integration and project settings will not create an unwanted duplicate deployment.

Add concurrency controls so a newer commit can cancel a stale Preview job. For production, prefer a serialized release job or a promotion process that prevents an older slow build from replacing a newer release. Keep a clear audit trail that records commit SHA, environment, test result, and deployment URL.

## Exercises and answers

1. Your team already gets Preview and Production deployments from Vercel's Git integration. What should you add first if you only need unit tests?
2. What does `vercel build` create, and what does `vercel deploy --prebuilt` do with it?
3. Why can prebuilt deployments behave differently for frameworks that use Vercel system variables at build time?
4. A pull request from an unknown fork changes the CI YAML. Should the job receive the production Vercel token?
5. Both Git integration and an external workflow deploy the same commit. Name two problems this can create.

### Answers

1. Add a test workflow and make its status required before merging. Avoid adding a second deployment path unless you need it.
2. `vercel build` creates Build Output API artifacts in `.vercel/output`; `vercel deploy --prebuilt` uploads those artifacts to create a deployment without running the normal Vercel-side build again.
3. In the prebuilt flow the build runs in the external CI worker, where Vercel's system build variables may not be present automatically. The app can therefore compile different values or fail unless the required values are provided safely.
4. No. Run untrusted tests without production credentials. Restrict secret-bearing deployment steps to trusted events and branches.
5. Duplicate builds/deployments and confusing status checks are two examples; wasted build usage and a race between deployments are also possible.

## Challenge: safe release pipeline

Design a pipeline for a React app. Pull requests must be tested and receive a Preview deployment. Production can deploy only after tests pass on `main`. Give your jobs, environment choice, credential protections, and one way to prevent stale deployments.

### Sample solution

Use a `verify` job for every pull request and push to `main`. It checks out the exact commit, installs from the lockfile, runs linting and tests, and performs a build check without production credentials. A Preview job depends on `verify`, runs only for approved pull-request contexts, pulls Preview settings, builds, and deploys prebuilt output. A production job runs only for `main`, depends on `verify`, requests the CI provider's protected `production` environment, pulls production settings, builds with production configuration, and deploys prebuilt output. Store a narrowly scoped Vercel token as a protected secret, never expose it to untrusted fork jobs, and enable a concurrency group so a newer Preview cancels an older one. Serialize production jobs and record the commit SHA with the deployment URL.

## Official references

- [Deploying Git repositories](https://vercel.com/docs/git)
- [Vercel CLI build](https://vercel.com/docs/cli/build)
- [Vercel CLI deploy](https://vercel.com/docs/cli/deploy)
- [Deploying from the CLI](https://vercel.com/docs/cli/deploying-from-cli)
- [Vercel for GitHub and external GitHub Actions](https://vercel.com/docs/git/vercel-for-github)
- [Vercel guide to GitHub Actions](https://vercel.com/kb/guide/how-can-i-use-github-actions-with-vercel)
