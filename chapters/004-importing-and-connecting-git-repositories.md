# Chapter 004: Importing and Connecting Git Repositories

## What you will learn

You will learn how a Git repository becomes a Vercel project, what changes after the connection is made, how production and preview branches work, and what to check when a repository does not appear in the import list.

## The repository connection in plain language

Your Git provider (for example, GitHub, GitLab, or Bitbucket) stores the source code and its commit history. Vercel connects to that repository so it can build and deploy selected commits. The Vercel project stores deployment configuration such as framework settings, environment variables, domains, and the branch used for production.

Connecting a repository does not copy your whole Git account into Vercel. The integration receives access according to the permissions you authorize. Vercel then uses provider events and repository information to respond to pushes and pull requests. Keep source control as the place where code changes are reviewed; use Vercel to build, preview, and serve those changes.

## Import a repository from the dashboard

The normal first-project flow looks like this:

1. Sign in to Vercel and select the account or team that should own the project.
2. Choose **New Project** (the label can change as the dashboard evolves).
3. Select the connected Git provider and find the repository.
4. If Vercel requests provider access, authorize only the appropriate account or repositories under your organization's policy.
5. Import the repository and review the project configuration before deploying.
6. Confirm the framework preset, root directory, build command, output settings, and environment variables.
7. Deploy, then open the resulting URL and inspect the build output.

For an organization repository, the importing user needs enough organization and repository access for the provider integration to install or use its connection. If the repository is missing, do not immediately make it public. First check which provider account is connected, which namespace is selected, and whether the integration has permission to access that repository.

## What happens after connecting?

When Git integration is enabled, a push or pull request can trigger a deployment. The configured **production branch** is the branch whose commits produce production deployments. Many repositories use `main`, but Vercel lets a project use another branch. Check rather than assume.

Other branches commonly create **Preview Deployments**. Each preview gives reviewers a URL for the code at a particular commit. A pull request can show the deployment status and preview link, depending on provider settings. When a reviewed change is merged into the configured production branch, Vercel can create a production deployment. The exact behavior can be affected by project settings, deployment protection, ignored build rules, or integrations.

A safe workflow is:

```text
feature branch -> preview deployment -> review and test -> pull request merge -> production deployment
```

This gives reviewers a chance to see the result before the production branch changes. A preview is still a real deployment: use test data and appropriate access controls, especially if the app contains private information.

## Configuration matters at import time

Before the first build, review the project configuration instead of accepting every detected value blindly.

- **Framework preset:** Does Vercel recognize the framework and build tool used by the app?
- **Root directory:** Does the repository root contain the application, or is it inside a folder such as `apps/web`?
- **Build command:** Does the command match the project's package scripts and package manager?
- **Output settings:** Does the framework produce output where Vercel expects it?
- **Environment variables:** Are required values present for the right environment? Keep secrets out of source code.
- **Production branch:** Is the correct branch selected to serve the live site?

For a monorepo, one repository can be connected to multiple Vercel projects, each using a different root directory. Chapter 006 covers this more deeply. When changing a root directory or build configuration, verify a preview build before relying on the production deployment.

## Connecting an existing Vercel project

A project can be connected to a Git repository during creation or later through its project settings. If the project is already connected to the wrong repository, use the documented Git settings to change or disconnect the connection. Before switching, confirm the target repository and production branch; changing a connection can affect which commits trigger deployments.

Keep these objects straight:

- **Git remote:** The URL configured in your local Git repository, such as `origin`.
- **Git provider integration:** The authorized connection between Vercel and GitHub/GitLab/Bitbucket.
- **Vercel project connection:** The specific repository assigned to a Vercel project.

A local `git push` to `origin` does not by itself prove that the Vercel project is connected to that same repository. Check the Vercel project's Git settings and verify the repository name.

## Troubleshooting a repository that is missing

1. **Check the provider selector.** You may be viewing a different Git provider or account namespace.
2. **Check authorization.** The Vercel integration may not have access to the repository or organization.
3. **Check organization policy.** Some organizations require an administrator to approve third-party apps.
4. **Check your role.** Access to view code is not always enough to install or manage an integration.
5. **Reauthorize narrowly.** If needed, update the integration's permissions through the provider's official settings, following organizational policy.
6. **Use a supported alternative.** If your provider is not supported for direct integration, Vercel documents CLI-based deployment options; review the current workflow before adopting one.

Do not solve a visibility issue by sharing a password, publishing private code, or creating a broad-access token. Fix the provider authorization and project mapping instead.

## Example: team website with pull-request previews

Suppose a team owns `acme/website` on GitHub. The team imports it into a Vercel project, confirms that `main` is the production branch, and checks the app's build settings. A developer pushes branch `update-header`. Vercel builds a preview for that branch. The developer and reviewer open the preview URL and check the layout. Once the pull request is approved and merged into `main`, Vercel builds the new production deployment. If the preview fails, the team fixes the branch without replacing the live production deployment.

## Exercises (with answers)

### Exercise 1: Match the system to its job

Where does the source code and commit history live, and where are deployment settings configured?

**Answer:** The source code and commit history live in the Git provider repository. Deployment settings are configured in the Vercel project, alongside any project configuration files in the repository.

### Exercise 2: Choose the production branch

Your Vercel project is configured to deploy `main` to production. A teammate pushes a commit to `feature/search`. What deployment should you normally expect?

**Answer:** A preview deployment, subject to project and Git integration settings. It should not replace the production deployment while `main` remains the configured production branch.

### Exercise 3: Repository is missing

You can browse a repository in GitHub, but it does not appear during Vercel import. Name two things to check before changing repository visibility.

**Answer:** Check that Vercel is using the correct GitHub account/organization and check whether the Vercel GitHub integration has authorization for that repository. Also check organization app-approval rules and your repository/organization role.

### Exercise 4: Verify the project mapping

Why is a successful `git push` not enough to prove that the intended Vercel project will deploy?

**Answer:** The local Git remote only identifies where Git pushes code. The Vercel project has its own repository connection, so that connection and production-branch setting must also match the intended repository.

## Challenge: design a review workflow

A site has a live `main` branch and a `feature/pricing` change. Describe a workflow that lets the team inspect the change before customers see it.

**One possible answer:** Push the feature branch to the connected repository, let Vercel create a preview deployment, and share the preview URL with authorized reviewers. Test the page and any environment-specific behavior, fix issues on the branch, and merge the pull request only after approval. The merge to the configured `main` production branch then triggers the production deployment. Verify its status and live URL afterward.

## Key takeaways

- Git stores the source; Vercel projects connect that source to build and deployment settings.
- Confirm workspace, provider, repository, root directory, and production branch during import.
- Feature branches generally produce previews; the configured production branch produces production deployments.
- A local Git remote and a Vercel repository connection are separate settings.
- Missing repository access is usually a provider permission or organization-policy issue, not a reason to expose private source.

## Official references

- [Deploying Git repositories with Vercel](https://vercel.com/docs/git)
- [Deploying GitHub projects with Vercel](https://vercel.com/docs/git/vercel-for-github)
- [Git settings for a project](https://vercel.com/docs/project-configuration/git-settings)
- [Deployment environments](https://vercel.com/docs/deployments/environments)
- [Preview deployments](https://vercel.com/docs/deployments)
