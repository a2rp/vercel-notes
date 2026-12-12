# Chapter 003: Vercel CLI Installation and Authentication

## What you will learn

This chapter shows how to install the Vercel Command Line Interface (CLI), check that it works, sign in safely, connect a local project directory to a Vercel project, and find help when a command is unfamiliar. The CLI lets you work with Vercel from a terminal, which is useful for local development, repeatable deployments, and automation.

## What is a CLI?

A command-line interface is a text-based way to give instructions to a program. Instead of clicking a Deploy button in a browser, you can type a command such as `vercel deploy`. The CLI reads your current directory, communicates with Vercel when needed, and prints a result or an error message.

The Vercel CLI is named `vercel`. You can run `vercel --help` to see commands and `vercel <command> --help` to learn about a particular command. For example:

```bash
vercel --help
vercel login --help
vercel deploy --help
```

Do not worry about memorizing all commands. Use help whenever you are unsure, and check the current official documentation for options that may have changed.

## Before you install

You need a Vercel account for commands that create or manage Vercel resources. You also need a JavaScript package manager such as pnpm, npm, or Yarn to install the CLI globally. If your project already uses one package manager, keep using that one to avoid confusion.

A global installation makes the `vercel` command available in terminals across folders. Vercel's documentation currently demonstrates installation with pnpm:

```bash
pnpm i -g vercel
```

You may also use npm or Yarn if those are your standard tools:

```bash
npm install --global vercel
```

```bash
yarn global add vercel
```

Package-manager behavior and global executable paths differ by machine. If the install succeeds but your terminal says `vercel` is not recognized, reopen the terminal first. If the error remains, check that your package manager's global binary directory is on your PATH; do not reinstall repeatedly without reading the message.

### Verify the installation

Ask the CLI for its version:

```bash
vercel --version
```

A version number confirms that the shell can find the executable. You can also ask for general help:

```bash
vercel --help
```

The CLI may show an update notice when a newer version exists. Follow the package-manager command you used to install it. For pnpm, the current docs show:

```bash
pnpm i -g vercel@latest
```

On a shared or managed computer, follow your organization's software policy before changing global tools.

## Sign in to Vercel

Run:

```bash
vercel login
```

Follow the prompt to complete authentication. Depending on the current CLI flow, it may ask for an email or open a browser/device authorization step. Confirm that you are signing into the correct Vercel account and team. Do not paste a password or one-time code into a source file, terminal transcript that you share, or chat.

When authentication succeeds, the CLI stores credentials using its supported local configuration. Treat that configuration as sensitive: do not commit it, upload it, or copy it into a project repository. A successful interactive sign-in is for your local CLI session; it does not automatically grant your teammates access to your Vercel account.

To sign out from the CLI, use:

```bash
vercel logout
```

This removes the CLI's local authentication state for that user environment. It does not delete your Vercel account or projects.

## Link a local directory to a project

Move into the application directory first, then run:

```bash
cd my-web-app
vercel link
```

The CLI will guide you through choosing the team scope and an existing project, or creating/linking a project according to the prompts. Check the selected account, team, and project before accepting. A project link stores local metadata, commonly in a `.vercel` directory. That metadata helps later commands know which project to use; it is not your application source code and should be handled according to your repository policy.

A simple sequence for a new local project is:

```bash
cd my-web-app
vercel login
vercel link
vercel --version
```

If the directory is already linked, inspect the project selection before running commands that deploy or change settings. You can also use supported options such as `--scope` or `--project` where appropriate; check `vercel --help` for exact current syntax.

### Avoid linking the wrong directory

A frequent mistake is running `vercel link` from the parent directory of your app. If a repository contains several apps, first enter the intended app folder. In a monorepo, you may link different app directories to different Vercel projects. The root directory and project mapping are important, so confirm the prompts and review the resulting project configuration before deploying.

## Authentication in automation

A CI job or script cannot complete an interactive browser sign-in. Vercel supports using an authorization token for automated CLI operations. Create a token with only the access needed, store it in your CI provider's encrypted secret store, and pass it to the CLI through the documented token option or the supported environment configuration.

Never put a real token directly in a committed command, README example, workflow file, or shell history. A safe placeholder looks like this:

```bash
vercel deploy --token "$VERCEL_TOKEN"
```

This example assumes your CI platform injects `VERCEL_TOKEN` as a protected secret. Token details, scopes, expiration controls, and recommended automation patterns can change; use Vercel's current authentication documentation. Rotate or revoke a token if it was exposed.

## Common problems and fixes

- **`vercel` is not recognized:** Verify the installation, restart the terminal, and inspect the package manager's global PATH.
- **The CLI asks you to log in:** Run `vercel login` and complete the current flow. A browser dashboard login and CLI authentication are related but may not be the same local session.
- **You linked the wrong team or project:** Run the link flow again from the correct application directory and verify the scope and project shown by the prompts.
- **Permission denied:** Check which account/team is active and whether that account has access to the selected project. Do not solve it by sharing another person's credentials.
- **A command option is unknown:** Use `vercel <command> --help` and consult the matching official CLI page; flags evolve over time.

## Exercises (with answers)

### Exercise 1: Check the command

Which command shows the installed Vercel CLI version?

**Answer:** `vercel --version`.

### Exercise 2: Start a sign-in

Write the command that begins interactive CLI authentication.

**Answer:** `vercel login`. Follow the current prompt and complete its secure sign-in flow.

### Exercise 3: Link an app

You are in a repository root that contains `apps/site`. What should you do before running `vercel link` for the site app?

**Answer:** Change into the intended app directory first, for example `cd apps/site`, then run `vercel link` and confirm the correct project/team selection.

### Exercise 4: Protect a CI token

Where should a deployment token be stored for an automated workflow?

**Answer:** In the CI provider's protected/encrypted secret storage, exposed to the job only as needed. Do not commit the token or paste it into a public log.

## Challenge: prepare a safe first deployment workflow

A small app is already in a Git repository. Write a sequence to install/check the CLI, sign in, link the app, and deploy a preview. Include one safety check.

**One possible answer:** Install with the team's package manager, such as `pnpm i -g vercel`; check `vercel --version`; enter the app directory; run `vercel login`; run `vercel link`; read the displayed team and project carefully; then run `vercel deploy` to create a preview. Review the returned URL and logs before deciding whether anything should go to production. Do not use `--prod` until the production workflow is intentionally approved.

## Key takeaways

- The `vercel` CLI brings common platform operations into the terminal.
- Verify installation with `vercel --version` and discover syntax with `--help`.
- Sign in with `vercel login`, then link the correct app directory to the intended project.
- Keep local authentication data and automation tokens out of Git.
- Always verify scope, project, and deployment target before production actions.

## Official references

- [Vercel CLI overview and installation](https://vercel.com/docs/cli)
- [Vercel CLI login](https://vercel.com/docs/cli/login)
- [Vercel CLI global options](https://vercel.com/docs/cli/global-options)
- [Link a local directory to a project](https://vercel.com/docs/cli/link)
- [Deploying a project from the CLI](https://vercel.com/docs/projects/deploy-from-cli)
