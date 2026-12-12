# Chapter 006: Project Root Directories and Monorepos

## What you will learn

A monorepo stores multiple applications or packages in one Git repository. You will learn how Vercel maps a project to a directory, how to import more than one app from the same repository, how shared packages affect builds, and how to verify that a change deploys the right application.

## Repository root versus project root

The **repository root** is the top-level directory tracked by Git. The **project root** (often called the Root Directory in Vercel settings) is the directory Vercel treats as the application for a particular Vercel project.

In a small repository, they may be the same:

```text
my-site/
├── package.json
├── src/
└── public/
```

In a monorepo, they often differ:

```text
company-platform/
├── apps/
│   ├── storefront/
│   │   ├── package.json
│   │   └── src/
│   └── admin/
│       ├── package.json
│       └── src/
├── packages/
│   └── ui/
├── package.json
└── pnpm-workspace.yaml
```

Here the Git repository root is `company-platform/`. The storefront app root is `apps/storefront`, and the admin app root is `apps/admin`. Each application may need a separate Vercel project because each can have its own build settings, environment variables, domains, and deployment history.

## Create one project per app directory

A common dashboard workflow is:

1. Select the team that should own the applications.
2. Import the monorepo repository for the first application.
3. Set that Vercel project's Root Directory to `apps/storefront`.
4. Verify the framework preset and workspace install/build behavior.
5. Create another Vercel project from the same repository for `apps/admin`.
6. Set the second project's Root Directory to `apps/admin` and review its own build settings.
7. Push a test change and inspect which project deployments run.

This produces two Vercel projects backed by one Git repository. Each project is separately configured. A single repository can be connected to multiple Vercel projects, subject to current product and plan rules.

From the CLI, current Vercel documentation supports linking monorepo projects from the repository root with `vercel link --repo`. CLI behavior and minimum versions can change, so verify the current CLI docs before using it in a team script. You can also link a particular local directory to a project using the standard project-linking flow.

## Root directory affects what the build can see

The root directory tells Vercel where the app's project files are. This affects how dependency installation and build commands are resolved. If the root is set to the wrong folder, Vercel may not find the intended `package.json`, framework configuration, or source files.

The root setting can also affect file visibility. Vercel documents that a project may not access files outside its configured root unless the relevant option for including source files outside the root is enabled. This matters when an app imports a shared package located elsewhere in the monorepo. Check the current monorepo and root-directory docs for the exact supported setting and its build implications.

For example, a storefront may import `packages/ui`. If the build cannot resolve that shared package, investigate:

- Is the repository using a supported workspace package manager and a valid lockfile?
- Does the app's package manifest declare the shared package dependency?
- Is the configured project root correct?
- Does the build need source files outside the root directory?
- Does the local production build work from the monorepo's intended workspace command?

Do not “fix” a shared-package import by copying files around without understanding the workspace graph. That can create duplicate dependencies and inconsistent local/production behavior.

## Install and build from a workspace

Monorepos often have one root lockfile and workspace-level scripts. The right install and build commands depend on the package manager and repository setup. For example, a root script might build a specific app, or a workspace command might select a package by name. Always compare the Vercel install/build configuration with the commands used by the project locally and in CI.

A generic layout could be:

```json
{
  "scripts": {
    "build:storefront": "package-manager-specific-command-for-storefront",
    "build:admin": "package-manager-specific-command-for-admin"
  }
}
```

The values above are illustrative placeholders, not executable commands. Use the package manager's actual workspace syntax and the scripts already defined in your repository. Keep the lockfile in the location expected by the package manager and Vercel's build configuration.

## Avoid unnecessary deployments

By default, a commit to a connected monorepo can trigger deployments for multiple connected projects. Vercel offers ways to skip projects unaffected by a change. This can reduce avoidable work, but it must be configured and tested carefully. Shared packages complicate the definition of “unaffected”: a change to `packages/ui` might affect both storefront and admin even though their app folders did not change.

Before enabling skip behavior, map the dependency graph. Test at least these cases:

1. Change a file only in `apps/storefront`.
2. Change a file only in `apps/admin`.
3. Change a shared package used by both.
4. Change a root-level config or lockfile.

Confirm that the correct projects build in each case. If an important dependency change is accidentally skipped, users may receive stale code.

## Common monorepo mistakes

- **Root directory points to repository root:** Vercel may not find the app's expected framework files.
- **Root directory points too deep:** The app may lose access to shared packages or configuration above it.
- **Two apps use one Vercel project by accident:** Their settings and deployment destinations may become coupled.
- **Workspace install assumptions differ:** A command that works from the repository root may fail from the app root if Vercel runs it elsewhere.
- **Shared package change is ignored:** Skipping unaffected apps without checking dependencies can leave a project outdated.
- **Multiple lockfiles conflict:** Different package managers or lockfiles can lead to inconsistent dependency resolution.

## Exercises (with answers)

### Exercise 1: Find the two roots

In the structure below, what is the repository root and what should the storefront Vercel project's root directory be?

```text
repo/
└── apps/
    └── storefront/
        └── package.json
```

**Answer:** The repository root is `repo/`. The storefront project's root directory should generally be `apps/storefront`, after verifying its workspace and shared-file needs.

### Exercise 2: Two applications

A repository has `apps/web` and `apps/api`, each deployed separately with different domains. How many Vercel projects are a sensible starting design?

**Answer:** Usually two projects, one for each app directory, so each can have independent build settings, environments, and domains. Confirm the architecture and current platform capabilities before finalizing.

### Exercise 3: Shared package failure

The storefront imports a workspace package from `packages/design-system`, but its deployment cannot find the package. Name two areas to inspect.

**Answer:** Check the workspace dependency declaration and package-manager/lockfile setup, and inspect whether the Vercel Root Directory/build configuration allows the build to access files outside the app directory. Also try the intended local workspace build.

### Exercise 4: Skipped deployment

A change in `packages/ui` affects both `apps/web` and `apps/admin`. Should both projects be treated as unaffected because their app folders did not change?

**Answer:** No. The shared UI package is a dependency of both apps, so both may need to build. Skipping rules must follow the dependency graph, not only the application folder paths.

## Challenge: map a documentation monorepo

A repository contains `apps/docs`, `apps/marketing`, and `packages/theme`. Both apps use the shared theme, but they have different domains. Propose a Vercel setup and a deployment test plan.

**One possible answer:** Create separate Vercel projects for `apps/docs` and `apps/marketing`, each connected to the same Git repository with the corresponding root directory and its own domain/environment settings. Confirm both apps can resolve `packages/theme` using the configured workspace and root visibility. Build locally using the repository's actual workspace commands. Then test a docs-only change, a marketing-only change, a theme change, and a root lockfile/config change. Ensure shared-theme changes rebuild both affected projects and that production branches/domains are correct.

## Key takeaways

- The Git repository root and a Vercel project's root directory are different concepts.
- A monorepo commonly uses one Vercel project per independently deployed application.
- Root-directory settings affect dependency installation, build context, and access to shared files.
- Shared packages and lockfiles make deployment skipping a dependency-graph problem.
- Validate each app and shared dependency with preview deployments before production.

## Official references

- [Using monorepos with Vercel](https://vercel.com/docs/monorepos)
- [Monorepo FAQ](https://vercel.com/docs/monorepos/monorepo-faq)
- [Configuring a build and root directory](https://vercel.com/docs/builds/configure-a-build)
- [Vercel CLI project linking](https://vercel.com/docs/cli/project-linking)
- [Vercel projects overview](https://vercel.com/docs/projects)
