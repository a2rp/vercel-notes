# Chapter 042: Collaboration, Comments, and Project Workflows

Vercel collaboration tools help developers, designers, product teammates, and reviewers discuss a running version of an application. A Preview deployment gives the team a concrete URL for a particular change; the Vercel Toolbar can add comments directly to that page. Good collaboration still depends on access settings, deployment protection, clear ownership, and a habit of turning feedback into an explicit code change.

## Learning goals

By the end, you should be able to:

- plan a review around a Preview deployment and its exact commit;
- share a deployment with internal or external reviewers safely;
- use toolbar comments as actionable feedback;
- understand where comments are available and who can add them;
- troubleshoot access and commit-author problems;
- define a simple review-to-release workflow.

## 1. Preview URLs make review concrete

When a connected repository creates a Preview deployment, reviewers can inspect the application before the change reaches the production branch. The Preview belongs to a particular deployment, which corresponds to source and build configuration at a moment in time. Put the Preview URL in the pull request and make sure reviewers know which commit it represents.

A practical review loop is:

```text
open pull request
  → Vercel creates a Preview deployment
  → reviewer checks pages and interactions
  → reviewer leaves actionable feedback
  → developer changes code and pushes again
  → updated Preview is reviewed
  → checks pass and pull request is merged
```

Avoid approving a change solely because the page loaded. Test the routes, viewport sizes, sign-in states, forms, links, and error states that changed. A Preview can still use different data or environment variables than production, so document known differences.

## 2. Vercel Toolbar comments

The [Vercel Toolbar](https://vercel.com/docs/vercel-toolbar) offers tools that can appear on deployments, including comments and other review aids. Vercel documents comments as available on Preview deployments by default for new projects, with team members able to comment by default. The exact setting can vary by account and project; see [Comments overview](https://vercel.com/docs/comments) and the current project configuration.

With a comment tool, a reviewer can attach a discussion to a visible part of the page. That is often clearer than saying “the button near the bottom is wrong.” Good feedback includes what the reviewer saw, expected behavior, and enough context to reproduce it.

Useful comment:

> On the Preview URL at a 375px viewport, the checkout button overlaps the price. I expected the button to appear below the total. Can we stack these elements on narrow screens?

Less useful comment:

> The page is bad.

Comments are review data, not a replacement for automated tests or a pull request review. If a comment identifies a bug, fix it in code, add a regression test when useful, and resolve or reply to the thread after verifying the updated deployment.

## 3. Sharing with team members and outside reviewers

Team members with access to a project can generally access its deployments. Sharing an external Preview is a separate access decision. Vercel's [sharing guide](https://vercel.com/docs/deployments/sharing-deployments) describes share controls for deployments. Depending on deployment protection and the chosen sharing setting, access may be limited to team members, individually invited people, or people who have a shareable link. Plan and project settings can affect the options.

Before sharing with a client or contractor, check:

- Does the deployment contain real customer data, private content, or production-like credentials?
- Is deployment protection enabled, and does the chosen share method bypass it?
- Should this person only view the page, or are comments needed too?
- When does access expire or need to be removed?
- Does the recipient need a Vercel account to participate?

A shareable link should be handled as an access credential. Do not post it publicly if the Preview contains sensitive information. A shared deployment does not automatically add an outside reviewer as a Vercel team member, but it can still provide access to that specific deployment under the selected sharing model.

## 4. Comments, pull requests, and ownership

Comments can be connected to pull-request review so feedback and source changes stay near each other. Use the pull request as the source of truth for merge decisions: list the expected behavior, tests, and unresolved issues there. Toolbar threads are excellent for visual context, while pull-request descriptions and checks are useful for the broader change record.

For each issue, decide who owns the next action. A clear workflow might label comments as `fix`, `question`, or `follow-up`, then require the author to respond before merge. Do not treat silence as approval for a security, accessibility, or data correctness concern. When a new push updates the Preview, ask the reviewer to verify the fix against that new deployment rather than an older URL.

## 5. Collaboration and Git identity troubleshooting

Deployment attribution depends on the Git provider and Vercel account connection. For private repositories, Vercel may be unable to identify a commit author if the user's Git account is not connected to their Vercel account or the user lacks the required team membership. Bot commits can also need provider-specific configuration. Vercel's [project collaboration troubleshooting guide](https://vercel.com/docs/deployments/troubleshoot-project-collaboration) gives a checklist; plan behavior may differ, particularly for private repository collaboration.

When a teammate's deployment fails, investigate in this order:

1. Read the deployment error and identify whether it is a build failure, permission failure, or author-attribution failure.
2. Confirm that the Git provider is connected to the correct Vercel user.
3. Confirm the user is part of the team or has the project's required access.
4. Check bot commit author configuration when automation created the commit.
5. Confirm the repository connection and project team scope.
6. Retry only after fixing the actual cause, then confirm a new deployment is associated with the expected commit.

Granting an owner role is rarely the right first troubleshooting step. Identify the missing permission and assign the least access that solves the problem.

## 6. A review policy that scales

For a small team, one reviewer may inspect the Preview and approve the pull request. A larger team can require code-owner review, automated checks, product review, or accessibility checks. Decide which changes need which reviewers. Keep production protection and team membership separate from public sharing permissions.

For every pull request, include:

- the purpose and user-visible behavior;
- the Preview URL and tested commit;
- routes or states that reviewers should inspect;
- tests and checks run;
- any Preview-versus-Production differences;
- rollback or feature-flag notes for risky changes.

This turns a generated Preview into a repeatable review artifact instead of a URL without context.

## Exercises and answers

1. Why should a pull request identify which Preview deployment the reviewer should inspect?
2. A reviewer says, “The page looks wrong.” Name two details that would make the feedback actionable.
3. A customer needs to comment on a Preview. What should you check before creating a share link?
4. A teammate's private-repository deployment fails before the build starts. What account relationships should you verify?
5. A developer fixes a toolbar comment and pushes another commit. What should the reviewer do next?

### Answers

1. A Preview corresponds to a specific commit. Naming the URL or commit prevents feedback from being attached to a stale version.
2. Include the exact page or element, viewport or state, observed behavior, expected behavior, and reproduction steps. Any two of these improve the report.
3. Check the deployment's data and secrets, protection settings, the recipient's intended access, whether the share mode bypasses protection, and when access should end.
4. Confirm the Git identity is connected to the correct Vercel user, the user has appropriate team/project access, and any bot author is configured correctly.
5. Open the newly generated Preview for the latest commit, verify the fix, and reply to or resolve the thread. The old Preview may not contain the change.

## Challenge: review a responsive pricing page

Your team changed a pricing page. A designer, engineer, and customer must review it. Describe a workflow that gathers useful feedback, limits access appropriately, and ensures fixes are checked before release.

### Sample solution

The pull request contains the user-visible change, automated test results, and the Preview URL for its current commit. The engineer checks routing, plan selection, and form submission; the designer checks visual layout at desktop and mobile widths. The customer receives a deployment share invitation limited to the Preview and only the comment capability needed; the team first confirms the Preview contains no sensitive data and understands whether the sharing setting bypasses deployment protection. Reviewers pin specific comments with viewport, reproduction steps, and expected behavior. The author fixes each accepted issue, pushes a new commit, and asks the reviewers to inspect the updated Preview. The team resolves threads only after verification, waits for required checks, and then merges to the protected production branch.

## Official references

- [Vercel Toolbar](https://vercel.com/docs/vercel-toolbar)
- [Comments overview](https://vercel.com/docs/comments)
- [Enabling and disabling comments](https://vercel.com/docs/comments/how-comments-work)
- [Sharing a Preview deployment](https://vercel.com/docs/deployments/sharing-deployments)
- [Troubleshoot project collaboration](https://vercel.com/docs/deployments/troubleshoot-project-collaboration)
