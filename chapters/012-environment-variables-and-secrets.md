# Chapter 012: Environment Variables and Secrets

## What you will learn

Environment variables let an application read configuration without hard-coding values into source files. They are often used for API endpoints, feature flags, and credentials. This chapter shows how Vercel environments work, how to manage local values, and how to prevent a secret from being exposed in Git or browser code.

## What is an environment variable?

An environment variable is a named value provided to a program when it runs or builds. For example, application code might read `API_BASE_URL` rather than embedding a service address throughout the code. This makes it possible for Preview and Production to use different values.

A simplified local `.env.local` file might look like this:

```dotenv
API_BASE_URL=https://api.example.test
PAYMENTS_SECRET_KEY=replace-with-a-local-test-value
```

These are placeholder values, not working credentials. Keep real secrets out of example files and source control. A repository should normally include an `.env.example` file with empty or clearly fake values, while `.env.local` is ignored by Git.

## Vercel environments

Vercel provides Local Development, Preview, and Production environments, and eligible plans support custom environments. A variable can be assigned to one or more environments. Use separate values when the behavior or service should differ:

| Environment | Common purpose | Example value type |
|---|---|---|
| Development | Your local machine | Local API or test database |
| Preview | Branch and pull-request deployments | Staging API or isolated test credentials |
| Production | The live application | Production service credentials |

A variable assigned only to Production will not automatically be available in Preview. If an app fails only in Preview, compare the selected environment and variable assignments before changing code.

Variables may be configured at project level or, where supported, shared at team level. Shared values can reduce duplication, but keep ownership and access in mind: a team-level value may be available to multiple projects. Scope each value to the projects and environments that need it.

## Add and update a variable

In the Vercel dashboard, select the correct team and project, open the Environment Variables settings, and add a name, value, and target environments. The UI may offer value types such as Config and Secret; use the current interface's secret-handling controls for credentials. Review the project access roles because project users may have access to configuration values according to the chosen type and current product behavior.

After changing a variable, create a new deployment or redeploy. Existing deployments keep the values they were built with; a settings change does not rewrite a deployment that is already serving traffic. This is important when rotating a credential: update it, deploy with the new value, verify the integration, and revoke the old value when safe.

## Use variables locally

You can manage local environment variables manually in a gitignored file or use Vercel CLI to pull Development values into `.env.local`:

```bash
vercel link
vercel env pull .env.local
```

Review the resulting filename and ensure it is ignored by Git. Do not paste the file contents into an issue, screenshot, or public terminal log. When you rotate or change a value, pull the latest Development values again as appropriate.

Frameworks may expose selected variables to browser code through naming conventions such as `VITE_` or `NEXT_PUBLIC_`. Any value exposed to client-side code should be treated as public because a visitor may inspect the downloaded JavaScript or network requests. Never use a public prefix for a password, private API key, signing secret, or database credential. The exact prefix depends on your framework; consult its official documentation.

## Build-time and runtime use

Some environment variables are needed while the app builds; others are needed when a server function handles a request. A value that is available at build time is not necessarily automatically available in every runtime context. Check your framework's behavior and Vercel's current documentation. Avoid printing variable values in build logs. If debugging a missing setting, log whether it exists or print a safely redacted description rather than the secret itself.

Example in Node.js server code:

```js
const apiBaseUrl = process.env.API_BASE_URL;

if (!apiBaseUrl) {
  throw new Error("API_BASE_URL is required");
}
```

This example should run only in server-side code. Browser-side code does not have access to arbitrary server environment values. Framework conventions differ, so verify where the code executes.

## Secret handling rules

- Never commit real credentials in `.env`, source code, build scripts, or documentation.
- Ensure `.env.local` and other secret-bearing files are in `.gitignore`.
- Use fake example values in samples and `.env.example` files.
- Limit who can view or modify project variables; review team and project access.
- Use separate credentials for development, preview, and production when possible.
- Rotate a credential if it was exposed, then redeploy with the replacement.
- Avoid printing secrets in logs, browser errors, analytics, or support tickets.

If a secret is accidentally committed, deleting it in a later commit is not enough: Git history still contains the old value. Revoke or rotate it first, then follow your provider's instructions for repository cleanup if needed.

## Example: third-party API key

The app calls a weather API. Put the real key in Vercel's server-only environment variable settings and reference it from server code. Configure a harmless test key or mock endpoint for Preview. Do not add the key to a browser bundle. If the API must be called directly by the browser, use the provider's public-key mechanism with appropriate domain restrictions and quotas; never expose a private credential.

## Common mistakes

- **Variable missing in one environment:** Confirm it is assigned to the environment where the deployment runs.
- **Updated value does not appear:** Create a new deployment; old deployments retain their prior build/runtime configuration.
- **Secret appears in JavaScript:** Remove the public-exposure prefix and move the call to a server-side function.
- **`.env.local` is committed:** Add it to `.gitignore`, rotate any exposed secrets, and inspect the repository history.
- **Debugging prints the value:** Log presence or a redacted status, never the raw credential.
- **Preview uses production data:** Configure a separate preview service or safe test dataset.

## Exercises (with answers)

### Exercise 1: Choose the environment

Where should the live payment-provider key be assigned for the public site?

**Answer:** Production, and only to the project/environment that needs it. Use separate test credentials for Preview and Development where possible.

### Exercise 2: Public prefix

A developer names a private database password `NEXT_PUBLIC_DATABASE_PASSWORD`. Is this safe?

**Answer:** No. A `NEXT_PUBLIC_` prefix is used by some frameworks to expose a value to browser code. Remove the public prefix, rotate the password if exposed, and use it only from trusted server-side code.

### Exercise 3: Variable change

You update a variable in project settings, but the existing deployment still behaves as before. Why?

**Answer:** Existing deployments do not automatically receive changed variables. Create a new deployment or redeploy so it uses the updated configuration.

### Exercise 4: Committed secret

A real API key was committed and then removed in a later commit. What is the first important response?

**Answer:** Revoke or rotate the key immediately because it remains in Git history. Then inspect exposure, remove it from the repo as appropriate, and redeploy with the replacement.

## Challenge: configure safe Preview and Production values

An app uses `PAYMENTS_SECRET_KEY` and `API_BASE_URL`. Propose how to configure these for local development, Preview, and Production.

**One possible answer:** Store local test credentials and a test API URL in a gitignored `.env.local`, or pull the Development values with `vercel env pull`. Configure Preview with sandbox payment credentials and an isolated test API. Configure Production with the live key and production API URL, accessible only to the server-side code that needs them. Do not use a public framework prefix for the payment secret. After adding or rotating values, create a deployment in the intended environment and verify behavior without logging the secret.

## Key takeaways

- Environment variables separate configuration from source code and can vary by environment.
- Preview, Development, and Production values are assigned independently.
- Variable changes apply to new deployments, not deployments already created.
- Client-exposed framework variables are public; never place private secrets behind a public prefix.
- Keep local files ignored, restrict access, and rotate any exposed credential.

## Official references

- [Vercel environment variables](https://vercel.com/docs/environment-variables)
- [Managing environment variables](https://vercel.com/docs/environment-variables/managing-environment-variables)
- [Sensitive environment variables](https://vercel.com/docs/environment-variables/sensitive-environment-variables)
- [Deployment environments](https://vercel.com/docs/deployments/environments)
- [System environment variables](https://vercel.com/docs/environment-variables/system-environment-variables)
