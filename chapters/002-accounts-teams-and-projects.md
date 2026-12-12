# Chapter 002: Accounts, Teams, and Projects

## What you will learn

By the end of this chapter, you will be able to explain the difference between a Vercel account, a team, a project, and a deployment; choose the right workspace for a project; invite collaborators thoughtfully; and recognize where access and ownership decisions affect your work.

## The four building blocks

Think of Vercel as a workspace for deploying web applications. Four words appear throughout the dashboard and documentation:

- **Account** identifies the person or organization signing in.
- **Team** is a shared workspace with members, billing, and resources. A personal account also has a personal workspace.
- **Project** is the Vercel configuration for an application connected to source code and deployment settings.
- **Deployment** is one built version of a project, created from a commit or another deployment action.

A single team may contain many projects. A project can have many deployments over time: previews for proposed changes and production deployments for the live site. These objects are related, but they are not interchangeable. For example, deleting a preview deployment does not mean you deleted the Git repository, and changing a project setting does not rewrite the source code in that repository.

### A simple analogy

Imagine a shared workshop:

- Your account is your identity and key.
- A team is the workshop room shared by a group.
- A project is one workbench with its own tools and settings.
- A deployment is a finished build placed on the display shelf.

The analogy is imperfect, but it helps you ask the right question: “Am I changing who can access the workshop, the project setup, or one particular published build?”

## Personal workspace or team workspace?

When you sign in, Vercel gives you a personal workspace. You can create or join teams as well. Use the personal workspace for experiments that only belong to you. Use a team workspace when an application should be managed by a group, when teammates need access, or when ownership should remain with an organization rather than a single employee.

Before importing a repository, check the active workspace in the dashboard. Creating a project under the wrong workspace can lead to confusing access, billing, and ownership later. The project may still be transferable, but transfers can have requirements and may not carry every connected detail in exactly the way you expect. Prefer to choose the intended owner before the first deployment.

### Example: a personal learning app

You are learning Vercel and want to publish a small recipe page. It is only for practice and has no collaborators. A personal workspace is a reasonable home. You can later move it if the project becomes shared, after reading the current transfer guidance.

### Example: a company dashboard

A team of four developers maintains an internal dashboard. Create or use the company team, connect the repository there, and grant each person the least access they need. If one developer leaves, the project remains in the team workspace instead of being tied only to that person's account.

## Projects and deployments

A project stores the Vercel-side configuration associated with an application. Depending on the framework and setup, this can include a Git repository connection, framework/build settings, environment variables, domains, access controls, and other options. The project does not have to represent an entire Git repository: in a monorepo, separate projects can be configured for separate application directories.

A deployment is an output produced from a project. Git-connected projects commonly create preview deployments for branch or pull-request changes and production deployments for the configured production branch. A project can therefore have a history of many deployments. A deployment usually points back to the source commit that produced it, which is useful when reviewing what changed or restoring a known-good version.

For example, suppose a repository contains a storefront and an admin app in `apps/storefront` and `apps/admin`. A team might create two Vercel projects that use the same repository but set different root directories. Each project then has its own settings and deployment history.

## Team members and access

A team can invite people and assign roles. Roles determine what a person can see or change. Vercel has team-level and project-level access concepts, and available roles or capabilities can depend on the plan and current product configuration. Names and permissions can change, so consult the current official role table before making a sensitive access decision.

Use **least privilege**: give someone the access required for their work, not the broadest role by default. A developer who only needs to inspect a preview may not need permission to manage billing, team members, or production configuration. Review access when responsibilities change, and remove access that is no longer needed.

Treat invitations as security-sensitive. Confirm the email address and intended team before inviting someone. Never paste passwords, personal access tokens, or secret environment values into a chat or a repository to help a collaborator get access. Invite them through Vercel's supported team workflow instead.

## A safe project setup checklist

1. Sign in to the correct Vercel account.
2. Switch to the personal workspace or team that should own the app.
3. Confirm that the intended collaborators are members of that workspace.
4. Import the right Git repository and verify the application root directory.
5. Review project settings, especially environment variables, domains, and access controls.
6. Deploy a preview and confirm it belongs to the intended project and workspace.
7. Before production use, confirm who can deploy, change settings, and manage team access.

## Common mistakes

- **Wrong workspace:** The project appears under a personal workspace when the organization should own it. Verify the workspace before importing.
- **Project and repository treated as the same thing:** A repository stores code; a Vercel project stores deployment configuration and connections. One repository can be used by multiple projects.
- **Preview confused with production:** A preview URL is useful for review, but it is not automatically the production site.
- **Overly broad access:** Giving every collaborator an owner-level role increases the impact of a mistaken or compromised account.
- **Assuming a transfer moves every detail:** Read Vercel's transfer documentation before moving an active project; inspect integrations and settings afterward.

## Exercises (with answers)

### Exercise 1: Identify each object

A developer signs in, opens the `acme-store` workspace, selects the `storefront` project, and sees a preview generated from commit `abc123`. Identify the account, team/workspace, project, and deployment.

**Answer:** The developer's login is the account. `acme-store` is the team workspace. `storefront` is the project. The preview created from `abc123` is the deployment.

### Exercise 2: Choose a workspace

A project is maintained by a company team, and its ownership must not depend on one employee. Which workspace should normally own the Vercel project?

**Answer:** The company's team workspace, after confirming the correct team is active. This keeps project ownership and collaboration with the organization.

### Exercise 3: Reason about a monorepo

A Git repository has two independent apps. Can each app have its own Vercel project?

**Answer:** Yes. Projects can point at different root directories in the same repository, so each app can have its own build configuration and deployment history.

### Exercise 4: Apply least privilege

A teammate only needs to review preview deployments. Should you automatically grant them the broadest team role?

**Answer:** No. Determine the narrowest available role or project access that supports the review task. Check Vercel's current role documentation because role names and capabilities can vary.

## Challenge: plan a workspace for a small team

A two-person startup has one Git repository for its public website. Both people need to review changes, but only one person should manage billing and team membership. Describe a sensible setup.

**One possible answer:** Create or use a team workspace owned by the startup, connect the website repository to a project in that workspace, and invite both people. Give the second person only the role needed to review and contribute. Keep billing and team-management access with the person responsible for those tasks. Use preview deployments for review, then let the configured production workflow publish approved changes. Recheck the current role table and plan capabilities when configuring access.

## Key takeaways

- Accounts identify people; teams provide shared workspaces.
- Projects hold deployment configuration; deployments are built versions of a project.
- Check the active workspace before importing a repository.
- Monorepos can use multiple projects with different root directories.
- Grant only the access people need, and verify current role capabilities in Vercel's documentation.

## Official references

- [Vercel accounts and teams](https://vercel.com/docs/accounts)
- [Access roles](https://vercel.com/docs/rbac/access-roles)
- [Managing team members](https://vercel.com/docs/rbac/managing-team-members)
- [Transferring projects](https://vercel.com/docs/projects/transferring-projects)
- [Vercel plans and features](https://vercel.com/docs/plans)
