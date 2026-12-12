# Chapter 019: Function Runtimes and Node.js Versions

## What you will learn

A runtime is the environment that executes your server-side function. It determines which language version, APIs, libraries, and system behavior your code can use. This chapter introduces Vercel's supported runtime choices, focuses on Node.js, and explains how to keep the deployed version compatible with local development.

## What is a runtime?

Your TypeScript or JavaScript file is not executed directly by a browser when it runs as a server function. Vercel builds it for a server-side runtime. The runtime provides the language engine and APIs, such as Node.js file/network APIs or standard Web `Request` and `Response` objects.

Vercel documents official runtimes including Node.js, Bun, Python, and Rust. Runtime availability and features can evolve, and framework adapters can affect how code is built. Select a runtime supported by your framework and the libraries your function needs. Do not choose one just because it is the newest or because it works locally.

## Node.js functions

Node.js is a common option for JavaScript and TypeScript server code. Vercel's Node.js runtime supports Node.js APIs as well as standard Web APIs such as `Request` and `Response`. In the documented function convention, placing a handler in the project's `api/` directory can create a function without extra runtime configuration; framework route handlers may use a different convention.

Use Node.js when your code depends on Node APIs, a Node library, or a framework integration that expects Node. If a library depends on native binaries, verify that its platform/architecture is compatible with the build and function environment. A package working on your laptop does not guarantee that its native extension works in the hosted runtime.

## Choose a Node.js version intentionally

Vercel's project settings select a Node.js major version for builds and deployments. The available versions and default can change as releases move through maintenance and end-of-life. Choose a version supported by both Vercel and your framework/dependencies. Prefer a maintained LTS version for production unless you have a tested reason otherwise.

The Vercel dashboard provides a project Node.js version setting. The `engines.node` field in `package.json` can also specify a major version and may take precedence according to Vercel's current documentation. Example:

```json
{
  "engines": {
    "node": "24.x"
  }
}
```

This value is an example from the currently documented major versions at the time this chapter was checked; confirm the live supported-version table before selecting a version. Vercel can roll out minor and patch updates within a selected major line, so a major-version pin does not necessarily freeze every patch release.

Keep your local Node version aligned with the project's intended major version. Teams commonly document it with `engines`, a version manager file, or both. If those sources disagree, developers may test on a different runtime than the hosted build.

## A careful version upgrade

A Node upgrade can expose deprecated APIs, stricter behavior, dependency incompatibilities, or native-module problems. Upgrade deliberately:

1. Check framework and package compatibility with the target Node major.
2. Update the project version setting and any version declaration consistently.
3. Reinstall dependencies only if the lockfile/package-manager workflow requires it.
4. Run lint, tests, and a production build locally on the target version.
5. Deploy a Preview and test routes, functions, and background behavior.
6. Review build/runtime logs and performance.
7. Promote through the normal production workflow, retaining a known-good deployment for recovery.

Do not change the Node version during an unrelated production incident unless the version itself is the cause and the change has been tested.

## Other runtime choices

The right runtime depends on the framework and code. Python may suit a Python API, while Rust or Bun may fit other supported workloads. The API shape, cold-start characteristics, package support, memory/duration options, and deployment instructions differ. Check the current runtime guide for the selected language before mixing it into an existing project.

Some projects also use the Edge Runtime for request handling. It has a different API and package-compatibility profile than Node.js. Edge Runtime concepts are covered later in this course; do not assume Node-only modules are available there.

## Compatibility checklist

Before deployment, check:

- Does the project select a supported runtime and major version?
- Does the framework support that version?
- Do dependencies declare compatible engine requirements?
- Does any package use native binaries or operating-system-specific code?
- Does local Node match the hosted major version?
- Are required APIs available in the selected runtime (Node versus Edge)?
- Can the build and a representative function request succeed in Preview?

When a deployment reports an engine mismatch, read the full build output. It may point to a framework or dependency requiring a different Node range. Avoid using `--force` or disabling checks without understanding the compatibility warning.

## Example: runtime mismatch

Your local machine uses Node 20, but the project config selects Node 24 and a dependency fails during the hosted build. First check whether the dependency supports Node 24 and whether the project should use that version. If not, set a supported compatible major consistently in Vercel settings and `package.json`, then reproduce locally. If the dependency is outdated, consider an upgrade with tests. Deploy a preview before production.

## Common mistakes

- **Assuming the local version is used in production:** The project setting and manifest can select another version.
- **Pinning to an obsolete major indefinitely:** Security updates and platform support change; review the supported table.
- **Conflicting version declarations:** Align the dashboard, `engines.node`, and local version-manager configuration.
- **Assuming all runtimes have the same APIs:** Node, Edge, Python, Bun, and Rust have different capabilities.
- **Testing only compilation:** Exercise the deployed function and its dependencies in Preview.
- **Ignoring native dependencies:** Confirm that compiled modules match the hosted environment.

## Exercises (with answers)

### Exercise 1: Runtime meaning

What does a runtime provide to a server function?

**Answer:** The execution environment, including the language engine and available APIs/libraries the function can use.

### Exercise 2: Local and hosted versions

Why should a developer compare local Node with the Vercel project's Node version?

**Answer:** Different major versions can change available APIs, engine compatibility, and dependency behavior, so local testing may not match the hosted build.

### Exercise 3: Version declaration

Where can a project declare its Node major version in `package.json`?

**Answer:** In the `engines.node` field, while also checking Vercel's current precedence and version-support documentation.

### Exercise 4: Node-only package at Edge

A dependency imports Node's `fs` module. Can you assume it works in an Edge Runtime function?

**Answer:** No. Edge has a different API and compatibility profile. Use a compatible package/runtime or move the operation to a Node.js function.

## Challenge: plan a runtime upgrade

Your application uses Node 20 locally and in Vercel. The team wants to move to a newer supported LTS major. Write a validation plan.

**One possible answer:** Check Vercel's current Node support, framework requirements, and dependency engine ranges. Update the project setting, `engines.node`, and local version tooling consistently. Run tests, lint, and production build on that major. Inspect native dependencies, then deploy a preview and test representative API functions and pages. Review errors/performance and only then merge or promote according to the release process. Keep the prior deployment available for rollback.

## Key takeaways

- A runtime defines the language environment and APIs available to a function.
- Node.js is widely used, but frameworks and dependencies determine compatibility.
- Keep Vercel, local, and manifest version choices aligned.
- Supported versions and defaults change; verify the live documentation.
- Test version changes with a local production build and a hosted Preview.

## Official references

- [Vercel function runtimes](https://vercel.com/docs/functions/runtimes)
- [Using the Node.js runtime](https://vercel.com/docs/functions/runtimes/node-js)
- [Supported Node.js versions](https://vercel.com/docs/functions/runtimes/node-js/node-js-versions)
- [Configuring Vercel Functions](https://vercel.com/docs/functions/configuring-functions)
- [Project settings](https://vercel.com/docs/project-configuration/project-settings)
