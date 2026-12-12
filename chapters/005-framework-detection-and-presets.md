# Chapter 005: Framework Detection and Presets

## What you will learn

A framework preset tells Vercel how your application is commonly built and where its output is produced. In this chapter, you will learn what Vercel can detect, what a preset changes, how to verify the detected settings, and when to choose a custom configuration.

## What is a framework preset?

A framework is a collection of tools and conventions for building an application. Examples include Next.js, SvelteKit, Nuxt, Astro, and many others. Each framework may expect different build commands and produce different output files.

A Vercel **Framework Preset** is a set of recommended build defaults for a framework. It can influence settings such as the build command, development command, and output handling. Vercel can inspect project files and automatically detect many common frameworks. Detection is helpful, but it is still a guess based on the repository structure. Review the selected preset and build settings before assuming the project is configured correctly.

A preset does not install your framework or write application code for you. Your repository still needs a valid package manifest, source files, and the scripts or configuration expected by the framework.

## How detection works at a high level

During project setup or deployment, Vercel inspects the configured project root. For a JavaScript project, it may look at files such as `package.json`, framework configuration files, and dependencies. It uses that information to select a likely preset and suggest settings. The precise detection rules can change as frameworks and platform support evolve.

Consider this simplified `package.json`:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build"
  },
  "dependencies": {
    "vite": "^6.0.0"
  }
}
```

This is a simplified teaching example, not a complete application manifest. It suggests a Vite-based project, but the source code and framework dependencies determine the actual application. If the project root is wrong, Vercel may not find this file and may fail to detect the framework.

## Review the detected settings

After importing a repository, inspect these values in the project's Build and Deployment settings:

1. **Framework Preset:** Does it match the framework the project actually uses?
2. **Root Directory:** Is Vercel looking at the directory that contains the app's package file and source?
3. **Install Command:** Does it match the package manager and lockfile?
4. **Build Command:** Does it run the project's production build script?
5. **Output Directory:** Does it match the framework's output behavior?
6. **Development Command:** If configured, does it start the project locally as expected?

For example, a Vite app commonly runs `npm run build` and writes static output to `dist`. A Next.js app has framework-specific output and usually should use the Next.js preset instead of being treated as a generic static directory. Do not copy these examples blindly: the framework version, project scripts, adapters, and repository structure matter.

## Use package scripts as the source of truth

A build command often calls a script from `package.json`. For example:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

Vercel may detect the project's package manager and install dependencies from the relevant manifest and lockfile. The build step then runs the configured command. If your local project uses `npm run build`, verify that this command works locally before overriding the Vercel setting.

This distinction matters:

- **Install command** prepares dependencies.
- **Build command** transforms source into deployable output.
- **Output directory** tells Vercel where framework output is located when that setting applies.

A successful install does not prove the build command is correct. Likewise, a successful build can still fail to serve the right files if the output configuration is wrong.

## When to keep the automatic preset

Keep the detected preset when:

- It matches the actual framework and major project structure.
- The default build succeeds without custom flags.
- The expected routes or pages work in the resulting deployment.
- You are using the framework's standard build process.

Prefer the framework preset over manually setting generic options when the framework has first-class support. Framework integrations can provide behavior beyond a single output folder, so treating every app as a static site can break server rendering, routing, image handling, or functions.

## When to customize settings

A custom setting can be appropriate when the project has a non-standard build script, custom framework adapter, or special output directory. Make one change at a time and verify it with a fresh deployment. Vercel project settings can be overridden for the project, and supported per-deployment configuration can also be defined in project configuration files. The exact supported properties and precedence are documented in the current project configuration reference.

For a plain HTML website with no build step, the **Other** preset can be appropriate. In that case, Vercel can serve files from a selected output directory or, depending on configuration, directly from the repository root. Be explicit about where `index.html` and assets live. Do not select Other merely because framework detection failed; first investigate whether the root directory is correct or required framework files are missing.

## Example: Vite app deploys a blank page

Suppose a Vite project builds successfully, but the deployment shows a 404 or blank page. Check the deployment build logs and verify:

- The Vercel project root points to the Vite app folder.
- The Build Command runs the expected build script, such as `npm run build`.
- The build output is actually created.
- The configured output directory matches the generated folder, commonly `dist` for a standard Vite setup.
- Asset and router base paths are appropriate for the deployed URL.

Do not change several settings at once. Fix the root directory first if it is wrong, redeploy, and then inspect the next error. If a local build fails too, solve the project build problem before troubleshooting Vercel-specific behavior.

## Common mistakes

- **Choosing a preset by habit:** Select the one matching this app, not a different app in the same repository.
- **Overriding a correct build command:** Unnecessary overrides can hide a broken package script or make future framework updates harder.
- **Setting an output directory for the wrong framework:** Some frameworks use more than static output files; follow their Vercel integration guidance.
- **Ignoring the lockfile:** A mismatched package manager or lockfile can produce different dependency versions in CI.
- **Confusing build output and source directory:** The output directory is generally generated by the build, not the folder containing your original source.

## Exercises (with answers)

### Exercise 1: Identify the settings

In one sentence each, describe the install command, build command, and output directory.

**Answer:** The install command installs project dependencies. The build command runs the production compilation or generation step. The output directory is the folder containing files or framework output Vercel needs to deploy when that framework uses an output-directory setting.

### Exercise 2: A missing preset

Vercel selects **Other**, but you know the repository contains a Next.js application. What should you inspect first?

**Answer:** Check the configured root directory and confirm it contains the Next.js application files and package manifest. Then verify framework dependencies and configuration. If needed, select the appropriate preset using the documented project settings.

### Exercise 3: Vite output

A standard Vite app runs `npm run build` and creates a `dist` directory. What should you compare with the Vercel settings?

**Answer:** Compare the configured build command with the `build` script and confirm the output directory points to the generated `dist` folder, unless the app uses a different configuration.

### Exercise 4: Static HTML

You have a site containing only HTML, CSS, and JavaScript files and no build process. What preset direction may be appropriate?

**Answer:** Use the **Other** preset and configure where the static files live, ensuring the deployed output contains the site's entry page and assets. Verify the current Vercel documentation for exact behavior.

## Challenge: diagnose a failed framework detection

A monorepo has its Vite app in `apps/catalog`. Vercel imports the repository root, selects **Other**, and cannot find a build script. Give a step-by-step fix.

**One possible answer:** Open the project's Build and Deployment settings and set the root directory to `apps/catalog`. Confirm that this folder contains the app's package manifest and lockfile arrangement. Select or re-detect the appropriate Vite framework preset, verify the install and build commands against its package scripts, and confirm the generated output folder. Run the production build locally, then trigger a preview deployment and inspect its logs and rendered pages before changing production settings.

## Key takeaways

- A preset supplies framework-aware build defaults; it does not replace application code.
- Auto-detection depends on the configured root and repository files, so verify the result.
- Keep install, build, and output settings aligned with the package manager and framework.
- Customize only when the project needs it, and validate changes with a preview deployment.
- Framework behavior and supported presets evolve; check Vercel's current documentation.

## Official references

- [Configuring a build](https://vercel.com/docs/builds/configure-a-build)
- [Vercel builds overview](https://vercel.com/docs/builds)
- [Project configuration reference](https://vercel.com/docs/project-configuration)
- [Troubleshooting build errors](https://vercel.com/docs/deployments/troubleshoot-a-build)
