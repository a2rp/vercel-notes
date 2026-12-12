# Chapter 001: Vercel and Web Deployment Foundations

## What you will learn

Vercel helps build and deploy web applications so other people can visit them at an internet address. Before using its dashboard or command line, understand what a project, deployment, build, preview, production environment, and runtime mean. These ideas make later setup screens much easier to follow.

By the end of this chapter, you should be able to describe Vercel's role, sketch a Git-to-deployment workflow, distinguish static from dynamic work, and explain what hosting does not automatically take care of.

## 1. The platform in plain language

Your computer is useful for writing and testing an application, but it is not usually the computer that serves every visitor. A hosting platform receives your source code, prepares it, and serves the resulting site or application over the internet. Vercel automates this process and groups settings, URLs, builds, server functions, domains, and diagnostics into projects.

A simplified path looks like this:

```text
source code -> build -> deployment -> URL visited by a user
```

The source is usually stored in a Git repository. A build installs dependencies and runs the framework's production command. The output might be HTML, CSS, JavaScript, images, and other static files. A dynamic application may also need server-side functions to answer requests or fetch data.

Vercel is not your Git provider, framework, database, or application itself. A framework such as Next.js or Astro defines how your app is structured. Git records source history. A database stores durable records. Vercel connects the repository and hosting workflow, and provides platform features around deployment.

## 2. Important vocabulary

### Project

A **project** is Vercel's configuration and dashboard grouping for an application. It can be connected to a repository and has settings such as its root directory, build command, environment variables, and domains.

### Deployment

A **deployment** is a built snapshot of a particular source state, often tied to a Git commit. It has a status and a URL. When code changes, another deployment is generally created; this gives you a distinct version to review.

### Preview and production

A **preview deployment** is a URL for reviewing a change before it becomes the live version. A **production deployment** is the version serving the project's production domain or alias. The precise branch rules depend on project and Git settings.

### Build and runtime

The **build** prepares source code into output Vercel can deploy. The **runtime** handles work after deployment, such as responding to an API request. A static page may need no application code to run for each visit; a personalized dashboard may need server-side runtime work.

### Environment variable

An **environment variable** is a named value provided to build-time or runtime code. It may be public configuration or a private credential. If your application sends it to browser JavaScript, it is visible to visitors and must be treated as public.

## 3. The usual Git deployment workflow

For a Git-connected project, a common path is:

1. Build and test the application locally.
2. Commit the change and push it to the connected repository.
3. Vercel receives the commit and starts a build.
4. If the build succeeds, Vercel creates a deployment URL.
5. Review that URL; after approval or merge, the configured production branch can update production.

For example, a Vite project might have these scripts:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

Vercel needs to know which command builds the project and where the result is located. Framework detection often supplies useful defaults, but inspect them rather than assuming every project uses the same commands. A different framework will have different scripts and output.

You can also deploy from a local folder with Vercel CLI. Git integration is a comfortable starting point because commits and pull requests create a reviewable history. Later chapters explain both workflows.

## 4. Static, dynamic, and hybrid applications

A **static site** consists of files that can be served directly, such as a portfolio, documentation site, or marketing page. A **dynamic route** may need to run code for each request—for example, to show signed-in account data. Many modern frameworks combine static pages, dynamic server-rendered pages, browser code, and API endpoints.

Vercel's build integration adapts the output of supported frameworks, but framework behavior is not identical across projects. Caching rules, routing, and server rendering can be framework-specific. When debugging a page, check both the Vercel configuration and your framework's deployment guide.

## 5. What hosting does not guarantee

A successful deployment means the build/deployment process completed; it does not prove the application is secure, fast, licensed correctly, or backed up. You are still responsible for:

- keeping private credentials on server-side code;
- choosing and protecting databases and user data;
- checking asset licenses and dependencies;
- testing preview and production behavior;
- selecting safe cache rules for personal or changing content;
- monitoring errors and checking current platform limits.

Treat Vercel as an important part of the delivery system, not a substitute for application design and maintenance.

## 6. First-project preparation

Before importing a real app, pick a small test project that contains no private keys. Confirm that it runs locally. Find its `package.json`, note the framework and build script, and identify whether it is static, dynamic, or hybrid. This lets you compare the project's actual settings with the platform's detected defaults.

```sh
npm install
npm run build
```

These commands are common examples, not universal Vercel commands. Use the scripts defined by your project's framework and package manager.

## Exercises (with answers)

### 1. Project or deployment?

The dashboard settings group is called what? What is the built result of a specific commit called?

**Answer:** The settings group is a **project**; the built result is a **deployment**.

### 2. Why inspect a preview URL?

**Answer:** It gives you a separate version to review before the production site changes. You can check layout, links, assets, and behavior first.

### 3. Are all Vercel pages dynamic?

**Answer:** No. Some pages are static files. Other routes may use functions, and many framework apps mix both approaches.

### 4. Is an environment variable always secret?

**Answer:** No. It might hold a public setting. Any value delivered to browser code is public, even if it began as an environment variable.

### 5. Does a green deployment prove the app is secure?

**Answer:** No. It proves the deployment process succeeded, not that the application has safe authentication, data handling, or secret management.

## Challenge: map an application to deployment

Draw a diagram for a small app from the source repository to the visitor. Include a Git commit, Vercel project, build, deployment URL, any server-side function, and any database. Mark which values can be public and which must remain secret.

**Suggested answer:**

```text
Git commit -> Vercel project/build -> deployment URL -> visitor
                                      |                 |
                                      | static assets   | browser code (public)
                                      + server function -> database/API
                                           (server-only credential)
```

The project settings control the build. The deployment is one built version. The browser receives public assets and can call a server endpoint. A private API credential stays in the server environment and is never included in browser-delivered code. A fully static app may not need the function or database.

## Key takeaways

- Vercel builds and deploys web applications and organizes project settings, deployment URLs, domains, and platform features.
- A project is a configuration grouping; a deployment is a built snapshot.
- Preview deployments support review before production changes.
- Frameworks influence build, routing, and caching behavior.
- Hosting does not remove your responsibility for security, data, licensing, testing, and performance.

## Official references

- [Vercel: Projects overview](https://vercel.com/docs/projects)
- [Vercel: Deploying Git repositories](https://vercel.com/docs/git)
- [Vercel: Project configuration](https://vercel.com/docs/project-configuration)
- [Vercel: Functions](https://vercel.com/docs/functions)
