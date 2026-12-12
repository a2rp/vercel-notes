# Chapter 013: Local Development with Vercel CLI

## What you will learn

Local development is where you make changes and test them before a preview or production deployment. Vercel CLI can connect local tooling to project settings and emulate platform features, but your framework's own development server is often the best first choice. This chapter explains when to use each workflow and how to handle local environment values safely.

## Start with the framework's dev server

Most web frameworks provide a local development command, usually defined in `package.json`. For example:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build"
  }
}
```

You would typically install dependencies and run the framework command:

```bash
npm install
npm run dev
```

Use the package manager and scripts that belong to the repository. A framework's own dev server may already support the routing, server functions, hot reload, and other behavior you need. Vercel recommends using the framework's own development command when it provides the required features; do not switch to `vercel dev` just because it exists.

## When `vercel dev` helps

`vercel dev` can run a local development server that emulates aspects of the Vercel deployment environment, including Vercel Functions or routing behavior for supported setups. It is useful when you need to test Vercel-specific behavior locally or when the application depends on platform configuration that is not represented by the framework's default dev server.

Before using it, install dependencies and link the directory to the correct Vercel project:

```bash
vercel link
vercel dev
```

Check that the linked team and project are the intended ones. A project-level Development Command setting may affect `vercel dev` for everyone on that team, so changes to that setting should be coordinated.

Local emulation is useful, but it may not reproduce every detail of cloud infrastructure, networking, caching, regions, or production traffic. Use a Preview deployment to verify behavior that depends on the hosted environment.

## Link and pull settings

The `.vercel` directory stores local project linkage and configuration used by some CLI commands. Follow your repository's `.gitignore` and team policy for whether linkage files should be committed. Never commit secrets or files containing downloaded environment values.

There are two related ways to pull project data:

```bash
vercel pull
```

This fetches project settings and variables for local CLI workflows such as `vercel build` or `vercel dev`, storing them in local Vercel configuration. If your project settings or variables change, run it again before a local build that relies on those values.

To create a conventional dotenv file for a framework dev server, use:

```bash
vercel env pull .env.local
```

This exports Development variables to the named file. Confirm `.env.local` is ignored by Git before using it. Do not print the file or commit its contents.

If you need to inject variables into a command without writing them into a dotenv file, current CLI documentation also describes `vercel env run -- <command>`. Use current `vercel env --help` for exact behavior and options.

## A practical local workflow

1. Pull the latest source branch from Git.
2. Install dependencies using the repository's package manager and lockfile.
3. Start the framework's dev server and confirm the basic application works.
4. If needed, link the directory with `vercel link` and sync local settings with `vercel pull`.
5. For a framework dev command that needs Vercel Development variables, run `vercel env pull .env.local` or use the documented environment-run command.
6. Use `vercel dev` only when you specifically need its local Vercel emulation.
7. Run tests and the production build locally.
8. Push a branch and verify the Preview deployment for hosted behavior.

A common flow is:

```bash
vercel link
vercel env pull .env.local
npm run dev
npm run build
```

If using `vercel dev`, use that in place of the framework server when appropriate. Avoid downloading Production secrets into a developer machine unless your organization has explicitly approved that access and there is a genuine need.

## Local and cloud differences

A developer's laptop and a hosted build can differ in operating system, Node.js version, CPU architecture, filesystem behavior, environment variables, and network access. If the build works locally but fails on Vercel, compare these differences and inspect the deployment logs. If it works locally but not in `vercel dev`, check local project linkage and Development settings. If it works in `vercel dev` but fails in a Preview, investigate hosted environment, permissions, and build/runtime limits.

The best way to identify the layer is to reproduce the same command and environment as closely as possible, then test a preview deployment before changing production.

## Common problems

- **Wrong project linked:** `vercel env pull` downloads values for the linked project. Confirm team and project before pulling.
- **Variable missing from local app:** Confirm it is assigned to Development, then refresh values with the CLI.
- **Framework server works, Vercel server does not:** Determine whether `vercel dev` is required and inspect the configured Development Command.
- **`vercel dev` fails to start:** Install dependencies, verify the project link, and read the command output. Check whether the framework's own dev server is the recommended option.
- **Local credentials leaked:** Remove the file from Git tracking, rotate exposed secrets, and review history/logs.
- **Local app differs from Preview:** Compare environment variables, Node version, root directory, and build command.

## Exercises (with answers)

### Exercise 1: Choose a server

Your framework's built-in dev command fully supports the routes and functions you use. Should you automatically replace it with `vercel dev`?

**Answer:** No. Use the framework's dev server when it already provides what the project needs. Choose `vercel dev` when you specifically need Vercel's local emulation.

### Exercise 2: Pull Development variables

Which command writes Development environment variables to `.env.local`?

**Answer:** `vercel env pull .env.local`. Confirm that the file is ignored by Git and never share its secret contents.

### Exercise 3: Settings changed

A teammate updated project environment variables. What should you do before relying on the new values locally?

**Answer:** Pull or export the latest values again with the appropriate CLI command, such as `vercel env pull .env.local` or `vercel pull`, depending on your workflow.

### Exercise 4: Local versus hosted

Your local build succeeds but the Preview deployment fails. Name two things to compare.

**Answer:** Compare the root directory/build command and runtime or package-manager versions. Also inspect Preview environment variables and the Vercel build logs.

## Challenge: create a safe local setup

A new teammate needs to run the app and a Vercel Function locally. Describe a setup that avoids exposing production secrets.

**One possible answer:** Have the teammate install dependencies using the repository's lockfile and link the app to the correct team project. Ask the owner to provide only Development environment values and use `vercel env pull .env.local` after confirming that file is gitignored. Start with the framework dev command; use `vercel dev` if Vercel-specific function emulation is required. Use test services and fake data, run the production build and tests, then verify a hosted Preview before merging. Never download Production credentials to the laptop for ordinary development.

## Key takeaways

- Start with the framework's own dev server when it covers the app's needs.
- `vercel dev` is useful for locally testing supported Vercel-specific behavior.
- `vercel pull` and `vercel env pull` serve related but different local workflows.
- Verify project linkage before downloading configuration or environment variables.
- Local emulation is not a substitute for checking a hosted Preview deployment.

## Official references

- [Vercel CLI `dev`](https://vercel.com/docs/cli/dev)
- [Vercel CLI `pull`](https://vercel.com/docs/cli/pull)
- [Vercel CLI `env`](https://vercel.com/docs/cli/env)
- [Local, Preview, and Production environments](https://vercel.com/docs/deployments/environments)
- [Deploying a project from the CLI](https://vercel.com/docs/projects/deploy-from-cli)
