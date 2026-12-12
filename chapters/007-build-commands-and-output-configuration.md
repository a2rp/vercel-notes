# Chapter 007: Build Commands and Output Configuration

## What you will learn

A deployment build has a few distinct stages: dependencies are installed, a build command runs, and the resulting application is prepared for deployment. This chapter explains each stage and helps you diagnose common command and output-directory mistakes.

## The build pipeline

For many projects, the flow is:

```text
source code + lockfile -> install dependencies -> run build command -> package deployment output
```

The exact steps depend on the framework and project configuration. Vercel can detect defaults for many frameworks, but project settings or configuration files may override those defaults. Treat the framework's own scripts and Vercel's build logs as your starting evidence.

### Install command

The install command prepares dependencies. A package manager reads the manifest and lockfile, then downloads the dependency versions expected by the project. Examples include `npm install`, `pnpm install`, and `yarn install`, but your repository's lockfile and package-manager settings should decide which tool to use.

Avoid switching package managers casually. If a repository uses `pnpm-lock.yaml`, forcing a different package manager may resolve versions differently or fail. Keep the lockfile committed and use the same package manager locally, in CI, and on Vercel where possible.

### Build command

The build command turns source files into the production-ready application or framework output. A common pattern is to call a `build` script in `package.json`:

```json
{
  "scripts": {
    "build": "vite build"
  }
}
```

Then the build command can be `npm run build` when the project uses npm. Other projects use framework-specific commands or workspace scripts. Check the actual project manifest; do not assume every app has the same command.

Vercel's framework preset often selects a default build command. If you override it in project settings or a supported configuration file, the override will affect future deployments. Make sure the command runs from the configured project root and exits successfully.

### Output directory

Many frameworks write generated files to a directory. Examples include `dist` for a standard Vite build or framework-specific output for a server-rendered app. The output directory tells the platform where generated static files are found when that setting applies.

The output directory is not necessarily the same as the source directory. For example, `src/` may contain source code while the build creates `dist/`. If Vercel reports that the output folder is missing, check the build log first: did the build run, and what folder did it actually create?

Some frameworks handle their deployment output through framework integrations, functions, or a platform-specific build output structure. For these projects, do not override the output folder based on a generic static-site example. Keep the matching framework preset unless the project has a documented reason to use different settings.

## Configure settings in one place at a time

Build behavior can be influenced by the dashboard, `vercel.json`, and in some setups programmatic project configuration. Supported properties and precedence are version-sensitive, so consult current docs before combining overrides. A simple rule for debugging is to change one layer at a time:

1. Read the project root and framework preset.
2. Compare the dashboard's install/build/output settings with the repository.
3. Inspect project configuration files such as `vercel.json`.
4. Run the same production build locally.
5. Make one correction and create a preview deployment.

This keeps the diagnosis understandable. If you change the build command, root directory, package manager, and output folder all at once, you will not know which change fixed or caused the result.

## Skip a build when the project is plain static files

A project containing only ready-to-serve HTML, CSS, and JavaScript may not need a compilation step. A plain static example could be:

```text
landing-page/
├── index.html
├── styles.css
└── app.js
```

For a project like this, you can use the appropriate generic/Other preset and configure the static file location. Depending on the setup, the build command can be left empty and Vercel serves the source files from the chosen location. Check the current settings behavior and make sure the resulting deployment contains `index.html` and all referenced assets.

Do not skip the build for a framework application just because its source files are visible in Git. Frameworks may need compilation, server functions, routing metadata, or asset optimization.

## Example: missing output directory

A Vite app builds locally, but Vercel reports that `dist` is missing. Use this checklist:

1. Open the deployment's build logs and confirm the install step succeeded.
2. Confirm the configured Build Command runs the app's actual build script.
3. Check that the command runs in the directory containing the correct `package.json`.
4. Run the production build locally and inspect which directory is created.
5. Compare that directory with the configured Output Directory.
6. Correct the mismatch and deploy a preview to verify.

If the build failed before creating output, changing the output folder will not solve the underlying compilation error.

## Example: correct command, wrong working directory

Suppose the repository is a monorepo and `apps/shop/package.json` contains the build script. A Vercel project rooted at the repository top may execute a command in the wrong context or install the wrong dependencies. Set the Vercel project root to the app directory or use the repository's intended workspace command and configuration. Then confirm shared package access as described in Chapter 006.

## Common mistakes

- **Using `npm install` in a pnpm project:** This may ignore the intended lockfile and create inconsistent dependency versions.
- **Setting the output folder to `src`:** Source is usually not generated output.
- **Guessing framework output:** Server-rendered frameworks may need more than a static folder.
- **Overriding a working default:** An unnecessary custom command can drift from framework conventions.
- **Editing only dashboard settings without checking config files:** A repository-level setting may also influence the build.
- **Debugging without local reproduction:** Running the production build locally can quickly separate app errors from deployment configuration issues.

## Exercises (with answers)

### Exercise 1: Separate the stages

What does an install command do, and what does a build command do?

**Answer:** The install command resolves and installs dependencies. The build command runs the project process that compiles, bundles, or generates production application output.

### Exercise 2: Find the output

Your build log says `vite build` completed and created `dist/`. Vercel expects `build/`. What is the likely issue?

**Answer:** The configured output directory does not match the generated directory. Set the output to the actual `dist/` folder or change the build configuration intentionally, then verify with a preview.

### Exercise 3: Keep the lockfile consistent

The repository has `pnpm-lock.yaml`. Why should you avoid replacing the install command with an unrelated package manager without a reason?

**Answer:** Different package managers may use a different lockfile or dependency resolution, producing builds that do not match local development. Use the repository's declared package manager and lockfile.

### Exercise 4: No build step

A site has only ready-to-serve HTML/CSS/JS. What must still be checked if the build command is skipped?

**Answer:** The project preset and static file location must be correct, and the deployed output must include `index.html` plus all referenced assets. Verify the deployed URL.

## Challenge: debug a failed build methodically

A React project builds locally using `npm run build` and creates `build/`. Vercel's build succeeds but the deployed site returns a not-found response. Give a short investigation plan.

**One possible answer:** Confirm the correct repository and root directory are selected. Read the Vercel build log to verify it runs the expected build command and creates the output. Compare the Output Directory setting with the local `build/` folder and correct a mismatch. Check whether the framework preset should handle output automatically, and inspect any custom configuration override. Create a preview deployment and verify the entry page and assets before promoting the change.

## Key takeaways

- Install, build, and output are separate parts of a deployment.
- Use the package manager and lockfile already selected by the repository.
- Inspect logs and real generated folders instead of guessing output paths.
- Framework presets can provide behavior beyond a static output directory.
- Change one setting at a time, reproduce locally, and verify with a preview deployment.

## Official references

- [Configuring a build](https://vercel.com/docs/builds/configure-a-build)
- [Builds overview](https://vercel.com/docs/builds)
- [Package managers on Vercel](https://vercel.com/docs/package-managers)
- [Static configuration with vercel.json](https://vercel.com/docs/project-configuration/vercel-json)
- [Troubleshooting build errors](https://vercel.com/docs/deployments/troubleshoot-a-build)
