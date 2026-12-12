# Chapter 015: Project Settings and `vercel.json`

## What you will learn

Vercel project settings control how a project is built, deployed, routed, and accessed. Some settings live in the dashboard; many deployment behaviors can also be described in a repository configuration file named `vercel.json`. This chapter explains when to use each and how to make a safe, reviewable configuration change.

## Dashboard settings and repository configuration

The dashboard is useful for settings that belong to a specific Vercel project or team, such as access, domains, environment variables, integrations, and build configuration. A configuration file is useful when behavior should be versioned with the source code, reviewed in pull requests, and reproduced across deployments.

These are related but not identical surfaces. Some project settings are only available in the dashboard, some properties can be set in `vercel.json`, and some values can be overridden by repository configuration. Check the current docs for the property you want to change and how precedence works. Avoid assuming that every dashboard option has a JSON equivalent.

## Where `vercel.json` belongs

Create `vercel.json` at the root of the Vercel project—the directory Vercel treats as that project. In a simple repo, this is usually the Git root. In a monorepo, it may be inside an application folder such as `apps/storefront/`.

A basic configuration can include the JSON schema URL for editor help:

```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json"
}
```

The schema enables autocomplete and validation in compatible editors. The file must still contain valid JSON: property names and string values use double quotes, and trailing commas are not allowed.

## Common uses

The supported configuration surface evolves. Current documentation lists properties for framework and build settings, deployment behavior, redirects, rewrites, headers, functions, regions, images, and more. Use the feature-specific documentation for exact schemas.

Here is a small redirect example:

```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "redirects": [
    {
      "source": "/old-guide",
      "destination": "/docs/getting-started",
      "permanent": false
    }
  ]
}
```

A redirect tells the browser that a URL has moved. A rewrite, by contrast, routes a request internally to another path or origin while keeping the original URL in the browser. Chapters 017 and later discuss these routing tools in detail.

A configuration file may also define a custom build command, for example:

```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "buildCommand": "npm run build"
}
```

Only add an override when the default is incorrect or the project needs a specific behavior. An override can mask a missing framework script or conflict with dashboard settings, so verify the final behavior with a preview deployment.

## A good configuration workflow

1. Find the project root and existing configuration files.
2. Read the current Vercel reference for the property you plan to use.
3. Add the smallest change that solves the need.
4. Validate the JSON and run the framework's local build.
5. Review the diff so no secret or unrelated setting was added.
6. Deploy a preview and test the affected URL or behavior.
7. Merge after review, then verify production if the change affects live routing or build behavior.

Treat `vercel.json` as executable deployment behavior in the broad sense: a redirect, build command, or header change can affect every visitor. Review routing and caching changes with the same care as code.

## Avoid duplicate configuration sources

A setting can sometimes be defined in the dashboard and in `vercel.json`. If the two disagree, the result may depend on documented precedence and the specific property. Make the intended source clear to the team. Avoid having a dashboard override that silently contradicts a repository file unless the difference is intentional and documented.

Keep configuration focused. A single file should not contain stale experiments, commented-out JSON snippets, or unrelated project-specific rules. JSON does not support comments; use a README or commit description to explain important choices.

## Security and sensitive values

Do not put secrets in `vercel.json`. Configuration files are usually committed to Git and visible to repository readers. Store API keys, private tokens, and passwords in environment-variable settings or an approved secret manager. A configuration file can refer to environment-variable names in some supported contexts, but do not assume arbitrary interpolation works; use the documented feature.

Also review whether settings make source files or build logs public, expose internal headers, or route traffic to an unintended origin. Test changes on a protected preview if the behavior is sensitive.

## Common mistakes

- **File in the wrong directory:** Vercel reads project configuration from the relevant project root; a monorepo may require the file inside the app directory.
- **Invalid JSON:** A trailing comma or single-quoted string can cause parsing failure.
- **Unneeded overrides:** A custom build command or framework value can break auto-detected behavior.
- **Conflicting settings:** The dashboard and repository file may express different values.
- **Stale property syntax:** Configuration schemas evolve; check current official docs.
- **Secrets committed in configuration:** Rotate exposed credentials and move them to the appropriate secret store.

## Exercises (with answers)

### Exercise 1: Find the config root

A Vercel project uses `apps/docs` as its Root Directory. Where should you normally look for the project's `vercel.json`?

**Answer:** In the configured project root, typically `apps/docs/vercel.json`, unless the project's documented monorepo configuration specifies another arrangement.

### Exercise 2: Redirect or rewrite?

You want a visitor who requests `/old` to end up seeing `/new` in the browser address bar. Which behavior do you want?

**Answer:** A redirect, because it sends the browser to the destination URL. A rewrite serves another destination internally while preserving the original browser URL.

### Exercise 3: A JSON parse failure

Why can a trailing comma break a `vercel.json` file?

**Answer:** JSON syntax does not allow trailing commas. Remove it and validate the file against the current schema.

### Exercise 4: Secret location

Should `PAYMENTS_SECRET_KEY` be added directly to `vercel.json`?

**Answer:** No. Keep the value in Vercel's environment-variable settings or an approved secret store and avoid committing the credential.

## Challenge: add a safe permanent URL change

Your team wants to move `/company` to `/about`. Describe the configuration and validation steps.

**One possible answer:** Read the current Vercel redirect schema, then add a redirect mapping `/company` to `/about` with the intended permanent/temporary behavior. Add it to the correct project's `vercel.json` with the schema reference, validate JSON, and inspect the diff. Deploy a preview, request `/company`, confirm the expected redirect status and destination, and verify that `/about` loads. Merge only after review, then test the production domain and check for redirect loops.

## Key takeaways

- Use dashboard settings for project/team controls and `vercel.json` for supported versioned deployment behavior.
- Put the file in the Vercel project's root directory and validate it against the current schema.
- Keep configuration changes small and test them in a preview deployment.
- Resolve dashboard/file conflicts intentionally; check documented precedence.
- Never commit secret values in `vercel.json`.

## Official references

- [Vercel project settings](https://vercel.com/docs/project-configuration/project-settings)
- [Static configuration with vercel.json](https://vercel.com/docs/project-configuration/vercel-json)
- [Project configuration overview](https://vercel.com/docs/project-configuration)
- [Redirects](https://vercel.com/docs/redirects)
- [Rewrites](https://vercel.com/docs/routing/rewrites)
