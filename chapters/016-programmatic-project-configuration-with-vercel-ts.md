# Chapter 016: Programmatic Configuration with `vercel.ts`

## What you will learn

Vercel supports file-based project configuration. `vercel.ts` is the programmatic TypeScript option: it runs at build time and can compute configuration from code. This chapter explains when that flexibility helps, how to export a typed configuration, and how to avoid brittle or unsafe dynamic rules.

## Three configuration-file choices

Vercel currently supports static configuration through `vercel.json` and `vercel.toml`, and programmatic configuration through `vercel.ts`. The static formats express fixed values. TypeScript can compute values dynamically, for example from build-time environment values or project structure. Use only one project configuration file at a time; do not keep `vercel.json`, `vercel.toml`, and `vercel.ts` together as competing sources.

Choose the simplest format that solves the problem:

- Use `vercel.json` if your team wants familiar JSON and static settings.
- Use `vercel.toml` if the team prefers TOML syntax and comments, where available.
- Use `vercel.ts` when you need typed helpers or computed configuration.

Configuration format support is evolving. Check Vercel's current project configuration docs before starting a migration.

## How `vercel.ts` works

Create `vercel.ts` at the Vercel project root. The module may contain code, but the final platform configuration must be exported in the expected `config` structure. The `@vercel/config` package provides TypeScript types and routing helpers.

Install the package using the repository's package manager, as shown in current Vercel docs:

```bash
pnpm add @vercel/config
```

Then create a typed file:

```ts
import { routes, type VercelConfig } from "@vercel/config/v1";

export const config: VercelConfig = {
  rewrites: [routes.rewrite("/about", "/about.html")],
};
```

This example maps an incoming request internally. It is only a small illustration; use the current helper definitions and configuration schema for real projects. The types provide editor autocomplete and can catch some shape mistakes, but they do not prove that a route behaves correctly at runtime.

## Why dynamic configuration can help

Suppose a platform hosts the same app for multiple tenants and each tenant needs a small set of build-time routing rules. A TypeScript config can derive those rules from controlled configuration data instead of maintaining many nearly identical files. Another use case is generating a list of routes from a trusted manifest.

Dynamic configuration is code, so it needs code-level review. Make the result predictable, validate input, and ensure the build can run without relying on a developer's personal machine. If the configuration calls an API at build time, consider network failures, credentials, reproducibility, and whether the remote response could unexpectedly change deployment behavior.

A good config should be understandable from the pull request diff. Avoid building a hidden policy engine in a configuration file when a straightforward static rule would work.

## Keep build-time inputs safe

Do not use secrets in routing decisions that become public configuration, and do not print environment values in build logs. If a value affects build output, distinguish public settings from credentials. Read only the exact variables needed and provide a clear failure message when a required value is missing.

For example, a runtime secret such as a database password usually belongs in environment-variable settings for the server-side code that needs it. It should not be embedded in generated redirects, public headers, or client-side code. Configuration code may run in the build process, so treat its dependencies and permissions as part of the build's security boundary.

## Migration from `vercel.json`

When migrating, copy the supported properties into the `config` export, then convert routing definitions to typed helper calls where appropriate. Do not leave both files in place “just in case”; the project should have one authoritative configuration file. Review the converted configuration against the original and test each behavior in a preview.

A safe migration checklist:

1. Inventory the existing file and identify every setting it controls.
2. Confirm that each property is supported in `vercel.ts` and check current type/helper names.
3. Install the documented helper package with the project's package manager.
4. Create the TypeScript config at the correct project root and export `config`.
5. Remove the old configuration file only after the new one is ready.
6. Run local validation/build and create a preview deployment.
7. Test redirects, rewrites, headers, and framework/build behavior that the config controls.

## Common mistakes

- **Two configuration files:** Keeping JSON and TypeScript together can create ambiguity or an unsupported setup. Use one.
- **Wrong export shape:** The config must be exported in the form Vercel expects; ordinary default exports may not be recognized.
- **Missing helper dependency:** Types and route helpers come from the documented `@vercel/config` package.
- **Dynamic code with hidden dependencies:** Fetching unpinned remote data can make builds unpredictable.
- **Assuming types replace testing:** Type checking does not prove route order or runtime behavior is correct.
- **Using a complex config for a simple rule:** Static JSON or TOML may be easier for maintainers.
- **Copying old APIs:** The configuration toolchain can evolve; verify import paths and supported properties in the current docs.

## Exercises (with answers)

### Exercise 1: Pick a format

You need one fixed redirect and no computed configuration. Which format is likely simplest?

**Answer:** A static format such as `vercel.json` or `vercel.toml`, depending on the team's preference and current project support. TypeScript is not needed for a fixed rule.

### Exercise 2: Required export

What named structure should a `vercel.ts` configuration provide?

**Answer:** An exported `config` value with the supported Vercel configuration properties, commonly typed as `VercelConfig`.

### Exercise 3: Both files exist

Your project has `vercel.json` and `vercel.ts`. What should you do?

**Answer:** Choose the intended format, migrate the needed settings, and keep only one project configuration file. Then validate a preview deployment.

### Exercise 4: Remote API at build time

What risks should you consider if the config fetches routing rules from an API during the build?

**Answer:** Network failure, response changes, authentication/secret handling, reproducibility, and whether malformed or untrusted data can affect deployed behavior. Validate inputs and make the build fail safely with a useful message.

## Challenge: migrate a static rewrite

A project has one static rewrite from `/help` to `/support/index.html`. Explain the steps to migrate it to `vercel.ts` without changing behavior unexpectedly.

**One possible answer:** Read the current `vercel.ts` and routes-helper docs, install `@vercel/config` with the repository package manager, and create a typed `vercel.ts` at the project root exporting `config` with the equivalent rewrite helper. Remove `vercel.json` so only one config remains. Check the diff and run local validation, deploy a preview, request `/help`, and verify that the response serves the support page while preserving the intended URL behavior. Merge only after review.

## Key takeaways

- `vercel.ts` executes at build time and exports its final settings through `config`.
- Use one project configuration file: JSON, TOML, or TypeScript.
- Prefer static config unless dynamic computation solves a real need.
- Dynamic config should be deterministic, validated, and safe with secrets.
- Test the generated behavior in a preview deployment after creating or migrating the file.

## Official references

- [Programmatic configuration with vercel.ts](https://vercel.com/docs/project-configuration/vercel-ts)
- [Project configuration overview](https://vercel.com/docs/project-configuration)
- [Static configuration with vercel.json](https://vercel.com/docs/project-configuration/vercel-json)
- [Vercel project configuration with TOML](https://vercel.com/docs/project-configuration/vercel-toml)
