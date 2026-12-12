# Chapter 010: Production Deployments, Promotion, and Rollback

## What you will learn

Production deployments serve the application intended for real visitors. This chapter explains the usual Git-based release path, the CLI production command, promotion of an existing preview, and rollback as an incident-recovery tool.

## Production deployment basics

For a Git-connected project, the configured production branch is the source of production deployments. Teams commonly use `main`, but a project may use another branch. A merged commit can trigger a new production deployment according to project and Git settings.

With the CLI, `vercel deploy --prod` explicitly targets production for a linked project. Treat this flag with care: it asks the platform to deploy to the live environment. Make sure you are in the correct directory and linked to the right project before running it.

A basic release flow is:

```text
feature branch -> preview -> review and checks -> merge to production branch -> production deployment -> verify
```

Do not treat “build succeeded” as the whole release check. Verify that the deployment is assigned to the intended project/domain, the expected commit is running, key pages load, and production logs show no new errors.

## Promote a preview deployment

Sometimes a team wants to promote an already-reviewed preview rather than wait for a normal Git merge workflow. Vercel supports promoting an existing deployment. The exact behavior depends on the deployment type and current platform flow.

An important distinction: promoting a preview deployment to production can trigger a new production build using production environment variables. The produced production deployment may therefore not be byte-for-byte identical to the preview, even if it uses the same source commit. Test the production result after promotion.

Before promoting:

1. Confirm the deployment belongs to the right project and commit.
2. Confirm the preview passed code review and checks.
3. Confirm production environment variables and integrations are correct.
4. Understand whether the action rebuilds or simply changes domain assignment.
5. Verify the production URL and runtime behavior after the action completes.

CLI syntax and prompts can change. Current docs include `vercel promote <deployment-url-or-id>` for promoting a deployment; read `vercel promote --help` before using it in a production procedure.

## Rollback: restore a known-good version

A rollback points production back to an earlier deployment so users can regain a working version while the team investigates a bad release. The Vercel CLI currently supports `vercel rollback`, with options to target a deployment depending on account/plan behavior. The dashboard also provides rollback actions for eligible deployments.

Rollback is an incident response step, not a code fix. It helps reduce impact quickly, but the bad commit may still remain in Git. After service is stable, identify the cause, fix it in source control, test a preview, and deploy a corrected version.

### Rollback cautions

- A rollback may restore an earlier build whose configuration is stale compared with current project settings.
- Rolling back a deployment does not necessarily update environment variables to match that old build.
- If your project uses scheduled jobs or other deployment-linked configuration, confirm what state is restored.
- Domain assignment and automatic production deployment behavior after rollback can depend on the rollback mechanism; review Vercel's current instructions and verify how normal releases resume.
- Check the current plan and role eligibility for the rollback options available to your team.

Because rollback behavior is operationally important and can change, do not copy a command from an old note into an incident runbook without validating it against the live CLI help and documentation.

## A careful incident sequence

When production breaks after a release:

1. Confirm the symptom and identify the current production deployment and source commit.
2. Check production logs and affected routes to understand whether the impact is ongoing.
3. If the issue is severe, follow your incident process and roll back to a known-good eligible deployment.
4. Verify the production domain and critical user flows after rollback.
5. Preserve the bad deployment ID, logs, commit, and approximate incident time for investigation.
6. Reproduce and fix the problem in Git; create a preview and run checks.
7. Deploy the fix through the normal release path.
8. Confirm production health and restore any intended deployment automation if the rollback process changed it.

If database migrations or external services are involved, a code rollback may not reverse those changes. Use a migration plan designed for compatibility and recovery; never assume the old application can safely use a newly changed database schema.

## Example: a broken navigation release

A production release causes the navigation menu to fail on mobile. The team confirms the issue is tied to the newest deployment and affects visitors. They roll back to the previous known-good production deployment, then verify the live domain and mobile menu. The team inspects the source diff and browser/runtime errors, fixes the responsive component on a branch, and tests a new preview. After review, the fix reaches production through the configured release process.

## Example: promoting a preview

A support fix has passed review on a preview deployment. The team confirms the project, commit, tests, and production configuration. They use the documented promote flow, monitor its result, then check the production domain and logs. Because promotion may use Production environment values and rebuild, they test the live behavior rather than assuming the preview result guarantees it.

## Common mistakes

- **Running `--prod` from the wrong project:** Check the linked project and scope before making a live deployment.
- **Promoting an unreviewed preview:** Confirm the exact source commit and required checks first.
- **Assuming rollback changes Git history:** It changes what is serving; it does not automatically revert the repository commit.
- **Assuming rollback changes secrets or databases:** Verify environment and data state separately.
- **Stopping after the rollback:** A rollback restores service but leaves root-cause work and a durable fix outstanding.

## Exercises (with answers)

### Exercise 1: Production target

In a Git-connected project, which branch normally creates production deployments?

**Answer:** The branch configured as the project's Production Branch. It is often `main`, but the setting should be verified.

### Exercise 2: CLI production flag

What does `vercel deploy --prod` ask Vercel to do?

**Answer:** Deploy the linked project to the production environment. Confirm the project and directory before running it.

### Exercise 3: Rollback versus code fix

Does rolling back automatically remove the bad commit from the Git repository?

**Answer:** No. A rollback changes the deployment serving production. The code history remains, and the team should still create and deploy a corrected commit.

### Exercise 4: Preview promotion

Why should you re-test after promoting a preview deployment?

**Answer:** Promotion can create a production build with Production environment variables, so production behavior may differ from the Preview build. Verify the live result.

## Challenge: prepare a recovery checklist

Write a short response plan for a release that causes a production 500 error on all routes.

**One possible answer:** Confirm the current deployment and production error spike from logs. If impact is severe, use the team's approved rollback procedure to restore a known-good deployment. Verify the production domain and a representative route, then monitor production logs. Record the failed deployment and commit. Investigate the build/runtime change and any database or environment changes, prepare a fix on a branch, validate it in Preview, and deploy through the normal production path. Recheck health and automation after recovery.

## Key takeaways

- Production changes should follow a reviewed, tested release path.
- `vercel deploy --prod` is an explicit live deployment action.
- Promotion may rebuild using production settings; test the result.
- Rollback can restore service quickly, but it does not fix source code or necessarily reverse data changes.
- Verify current rollback behavior and permissions from Vercel docs and CLI help before an incident.

## Official references

- [Promoting deployments](https://vercel.com/docs/deployments/promoting-a-deployment)
- [Promote a preview deployment to production](https://vercel.com/docs/deployments/promote-preview-to-production)
- [Roll back a production deployment](https://vercel.com/docs/deployments/rollback-production-deployment)
- [Instant rollback](https://vercel.com/docs/instant-rollback)
- [Vercel CLI rollback](https://vercel.com/docs/cli/rollback)
