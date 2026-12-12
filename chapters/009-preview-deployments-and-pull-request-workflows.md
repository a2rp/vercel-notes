# Chapter 009: Preview Deployments and Pull Request Workflows

## What you will learn

Preview deployments let you test a change in a deployed environment before it reaches production. This chapter explains how previews are created, how branch and commit URLs differ, how to use them in pull requests, and what to check before sharing a preview link.

## What is a preview deployment?

A preview deployment is a pre-production deployment of a particular version of your project. With a Git-connected Vercel project, pushing to a non-production branch or opening/updating a pull request can create a preview, depending on your provider and project configuration. Deploying with the CLI without a production flag also normally creates a preview deployment.

Every deployment has its own generated URL. This gives a reviewer a real version to open without changing the production site. A preview is useful for checking a new page, reviewing responsive layout, testing a form with safe test data, or confirming that a proposed fix works in the target hosting environment.

A preview is not the same thing as local development. It is built and served by Vercel and may use Preview environment variables and Preview-specific protection settings. The deployed code can behave differently from your laptop if environment values, data, domains, or framework settings differ.

## Branch URL and commit URL

Vercel may provide a branch-specific URL and a commit-specific URL:

- A **branch-specific URL** follows the latest deployment for that branch. It is convenient for repeatedly reviewing ongoing work.
- A **commit-specific URL** identifies one exact deployment and is useful when you need to discuss or preserve a specific build result.

If a reviewer bookmarks a branch URL, it may show newer code after the next push. When discussing a particular bug or screenshot, include the commit or exact deployment link so everyone knows what version they are viewing.

## A pull-request review flow

A practical workflow looks like this:

```text
create branch -> commit and push -> preview deploys -> review URL -> update branch -> approve and merge
```

For example, a developer creates `fix/mobile-navigation`, pushes a change, and opens a pull request. Vercel creates a preview deployment and may post its URL or status to the pull request. The reviewer opens the preview on desktop and mobile sizes, tests the navigation, and leaves feedback. The developer pushes a correction to the same branch. A new deployment is produced for the updated commit. After the review and required checks pass, the pull request is merged to the configured production branch.

The exact integration behavior depends on the Git provider and project settings. If no preview appears, check the Vercel project's Git connection, branch/deployment settings, the provider app permissions, and deployment logs.

## What should reviewers test?

Use the preview to validate the change in context. A short review checklist can include:

- Does the affected page load at the preview URL?
- Do links, forms, and navigation behave as expected?
- Is the layout usable at common mobile and desktop widths?
- Are images, fonts, and static assets loaded correctly?
- Does the change work with the Preview environment configuration?
- Does the page avoid exposing private or real customer data?
- Are there browser-console errors or failed network requests?

A preview does not replace code review, automated tests, accessibility checks, or security review. It adds an environment where reviewers can observe the change.

## Preview environments and secrets

Vercel distinguishes Local, Preview, and Production environments. Environment variables can have different values for each. For example, a Preview deployment can use a test API endpoint while Production uses the live service. This separation reduces the chance that a reviewer action changes real data.

Do not put production secrets into a public pull request or paste them into review comments. Use the platform's environment-variable controls and choose appropriate Preview values. Also decide who can access preview deployments. A generated URL can be shareable, but access behavior may be affected by Deployment Protection. Verify the current protection settings before using previews for confidential applications.

## Common problems

- **No preview appears:** Confirm that the Git repository is connected, the branch is not configured as production, and the commit is eligible to deploy. Review deployment events and permissions.
- **Preview is protected:** The deployment may require Vercel authentication or another access method. Ask the project owner to configure intended reviewer access; do not disable protection casually.
- **Preview shows old code:** Check whether you opened a branch URL or a commit URL, then compare the deployment's commit hash with the pull request's latest commit.
- **Preview works but production does not:** Compare environment variables, domains, branch settings, and production-only integrations. A preview validates only its own environment.
- **Preview URL is shared externally:** Confirm the information and test data visible there are appropriate for every recipient.
- **Review comments refer to different versions:** Include the commit-specific deployment URL and branch name in the review context.

## Example: test a pricing page safely

A team changes its pricing page. The feature branch preview uses a test billing provider key and dummy account data. The reviewer checks the displayed plans, keyboard navigation, mobile layout, and checkout flow up to the point where a test transaction would occur. The reviewer does not enter real payment data. After approval, the pull request is merged and the configured production branch creates the production deployment using the production environment values.

## Exercises (with answers)

### Exercise 1: Why use a preview?

A developer wants feedback on a new header before changing the public site. Which deployment type should they share?

**Answer:** A preview deployment for the feature branch or pull request, assuming the project is configured for previews. It allows review without first replacing the production version.

### Exercise 2: Branch URL changed

A tester revisits a branch-specific preview URL and sees new content. Why might it have changed?

**Answer:** The branch-specific URL can follow the latest deployment for that branch. A new commit may have produced a newer preview. Use a commit-specific URL to refer to one exact build.

### Exercise 3: Production data in Preview

A Preview deployment is connected to a real production database. What should the team consider?

**Answer:** This is risky because preview code or testers could read or modify live data. Prefer isolated test data and Preview-specific environment values, and review access protection before sharing the URL.

### Exercise 4: Preview not created

Name two checks if pushing a pull request does not create a preview.

**Answer:** Verify the Vercel project is connected to the correct repository and check the Git provider integration permissions. Also inspect branch settings, project deployment settings, and any deployment errors.

## Challenge: write a preview review plan

Your team changes an account settings page that uses an API. Write a short plan covering deployment, configuration, review, and merge.

**One possible answer:** Push the branch and wait for its preview deployment. Confirm the deployment is tied to the latest commit and that Preview environment variables point to a test API with test data. Confirm preview access is limited to intended reviewers. Test the page, form validation, keyboard interaction, mobile layout, network requests, and browser console. Record findings against the exact deployment link, fix issues on the branch, and repeat the preview review. Merge only after the team's code and automated checks pass, then verify the resulting production deployment separately.

## Key takeaways

- A preview gives a testable deployment for proposed code without immediately changing production.
- Branch URLs can move forward; commit URLs identify a particular deployment.
- Preview and production environments may use different settings and data.
- Protect previews that contain sensitive information and use safe test data.
- Review the latest deployment's commit before giving feedback or approving a change.

## Official references

- [Preview and production environments](https://vercel.com/docs/deployments/environments)
- [Deploying Git repositories](https://vercel.com/docs/git)
- [Deployments overview](https://vercel.com/docs/deployments)
- [Generated deployment URLs](https://vercel.com/docs/deployments/generated-urls)
- [Deployment Protection](https://vercel.com/docs/deployment-protection)
