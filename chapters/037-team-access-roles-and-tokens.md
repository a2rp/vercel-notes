# Chapter 037: Team Access, Roles, and Tokens

## What you will learn

Vercel team access determines who can change projects, deploy code, manage environments, and view sensitive configuration. This chapter explains team and project roles, least privilege, member reviews, API tokens, CI credentials, and revocation. The main goal is to give each person and automation only the access it needs—and to remove access when it is no longer needed.

## Team access is an important production control

A person with broad team access may be able to change project settings, production deployments, environment variables, or billing. A token can act through the API with the permissions available to its owner or configured scope. Treat invitations, roles, and tokens as part of your production security boundary.

Before inviting someone, write down what they need to do:

- View a deployment and leave feedback?
- Deploy code to a project?
- Manage project environment variables?
- Manage team members or billing?
- Configure security controls across projects?

Choose the smallest role that permits the required work. Access models and plan availability can change, so use the current Vercel role reference when assigning a new person.

## Team roles and project roles

Vercel distinguishes between roles that apply across a team and roles scoped to individual projects. Common team roles include:

| Role | Typical purpose |
|---|---|
| Owner | Full control of team, projects, members, and settings |
| Member | Broad project/team work, with some restrictions compared with an owner |
| Developer | Builds and deployments with restricted team-wide administration |
| Security | Manages security-related controls where available |
| Billing | Billing oversight and typically read-only project access |
| Viewer | Reads project/deployment information without changing settings |
| Contributor | Can be assigned to selected projects and a project-level role where supported |

The actual permission matrix is more detailed than this summary. Some roles or project-level access controls are limited to Pro or Enterprise plans. Team owners and members may effectively have administrator access to projects; do not invite someone as a team member when a narrower contributor/project role would be sufficient.

Project roles can allow a contributor to be a project administrator, developer, or viewer for selected projects. This is useful when a contractor needs one project but should not see every application in the team. Access groups, where available, can simplify managing project assignments for groups of people.

For continuity, keep at least two trusted owners where the plan and team structure support it. If only one person can manage billing, authentication, and roles, their account loss can become an operational outage. Owners should still use strong MFA and should not share accounts.

## Invite, review, and remove members

An owner should invite people through the team Members settings, assign an appropriate role, and confirm the correct team is selected. Do not share a personal login or token as a substitute for inviting a colleague. Individual identities make audit history and access revocation clearer.

Review membership periodically and after role changes or offboarding. Remove inactive users, expired contractors, unused integrations, and stale access grants. Check project-level access, preview sharing, and deployment bypass secrets too; deleting a team membership may not automatically clean every external CI secret or shared link.

When a person changes responsibilities, adjust the role rather than leaving broad access because “they might need it later.” Record who approved sensitive production access and why.

## Personal Access Tokens and API credentials

A Vercel Personal Access Token (PAT) authenticates API or automation requests. Create it only when a workflow needs API access. Choose the correct account/team scope and expiration if the token creation UI supports those choices. Copy it only into a secure secret manager or CI secret store. Never commit it, place it in a client bundle, add it to a URL, or paste it into logs.

A PAT generally inherits substantial authority from its account and selected scope. A narrow team scope is safer than broad account access when the workflow targets one team. Tokens may be revoked or expire; understand who owns the token and what fails when it is revoked. Prefer separate tokens for separate systems so that one leak does not require changing every integration.

The Vercel CLI can authenticate interactively and store credentials using the configured local credential store. Do not copy its internal credential file into the repository or a shared machine image. For local scripts, use `vercel login` or the current supported authentication flow; for CI, use a dedicated secret or a supported federation mechanism. Avoid asking every developer to paste a token into shell history.

## Prefer short-lived identity where possible

For workloads that need temporary access to a cloud provider, OpenID Connect (OIDC) federation can exchange a Vercel-issued short-lived identity token for cloud credentials. This avoids storing a long-lived cloud access key in Vercel environment variables. Configure the cloud provider's trust policy to match the intended Vercel team/project/environment claims; do not accept any token from any issuer without validating its audience and claims.

Vercel integrations and modern SDKs may also use project-scoped OIDC credentials automatically. Prefer these supported identity flows over static tokens when available. A PAT may still be needed for APIs or external CI systems that do not support federation, so protect it carefully and give it an expiration/review date.

## Put tokens in the right place

For a CI system, save a PAT as an encrypted secret variable and reference it at runtime. Do not write it into the workflow YAML. Avoid printing the environment or enabling shell tracing (`set -x`) in a job that has credentials. Restrict which branches and users can trigger privileged workflows, especially for untrusted pull requests from forks.

Example pattern (the specific CI syntax varies):

```yaml
steps:
  - name: Deploy with Vercel
    env:
      VERCEL_TOKEN: ${{ secrets.VERCEL_TOKEN }}
    run: vercel deploy --token "$VERCEL_TOKEN"
```

The example shows the credential coming from the CI secret store; it should not be replaced with a literal token. Check the current Vercel CLI deployment instructions for flags and recommend OIDC or Git integration where appropriate. A token exposed in build output must be considered compromised even if the log is later deleted.

Do not expose a Vercel API token with a public environment prefix such as `NEXT_PUBLIC_`. Browser JavaScript is visible to every visitor. If client code needs to access your app, make a server endpoint that performs the narrowly authorized operation rather than giving the browser a Vercel credential.

## Rotate and revoke safely

Rotate a token when its owner leaves, its purpose ends, it may have leaked, or the provider's policy requires rotation. A safe planned rotation often looks like:

1. Create a replacement credential with the narrowest supported scope.
2. Update the CI or integration secret.
3. Run a controlled test and confirm the workflow works.
4. Revoke the old token.
5. Search logs and repositories for accidental exposure, without printing the token value.
6. Record the new owner, purpose, scope, and review date.

If a token leaks, revoke it immediately instead of waiting for a convenient maintenance window. Then inspect deployment and API activity, replace dependent credentials, and check whether the token could access Production settings. Removing a leaked token from the latest Git commit does not invalidate it.

## Common mistakes

- **Giving every collaborator Owner:** Use Viewer, Developer, Security, Billing, or project-scoped access according to the task.
- **Sharing one user's PAT with the whole team:** Use separate identities or a dedicated automation credential so ownership and revocation are clear.
- **No expiration or review date:** Set an expiration where available or schedule recurring credential reviews.
- **Putting tokens in a workflow file:** Use the CI platform's encrypted secrets or supported federation.
- **Running privileged CI on untrusted code:** Fork pull requests and untrusted branches should not receive production credentials.
- **Assuming revocation removes all access:** Also review shareable links, deployments, integrations, environment variables, and other CI secrets.
- **Keeping a leaked credential because the commit was deleted:** Revoke/rotate first; history cleanup comes afterward.

## Exercises (with answers)

1. **A designer only needs to view Preview deployments and comment. Should they be an Owner?**
   **Answer:** No. Assign a viewer role or the narrowest supported access that permits preview review and comments.

2. **A deployment pipeline only targets one Vercel team. What should you consider when creating its PAT?**
   **Answer:** Scope the token to the needed team if the interface allows it, restrict use to the CI secret store, set an expiration/review date, and avoid broad account access.

3. **A PAT appears in a GitHub Actions log. What is the first action?**
   **Answer:** Revoke or rotate it immediately. Then inspect its scope and usage, replace the CI secret, and clean the log/repository exposure as appropriate.

4. **Why is OIDC federation often preferable to a static cloud key in a Vercel environment variable?**
   **Answer:** OIDC can provide short-lived credentials at runtime/build time without storing a long-lived cloud key, reducing exposure and rotation burden when properly scoped.

5. **A workflow uses a production token for both Preview and Production builds. What should change?**
   **Answer:** Separate credentials and permissions by environment, ensure untrusted Preview code cannot access production secrets, and use a limited Preview token or identity.

## Challenge: least-privilege access plan

Your team has a billing lead, a frontend contractor who needs one project, a QA reviewer, and a CI deployment workflow. Propose suitable access and credentials, plus a quarterly review process.

### One possible solution

1. Assign the billing lead the Billing role, not Owner, unless they also need administration.
2. Invite the frontend contractor as a Contributor with project-level Developer access only to the one project, if supported by the plan. Remove access at contract end.
3. Give QA a Viewer or narrow preview-sharing access with no environment-setting permissions.
4. Use Git integration or OIDC-backed deployment where possible. If CI needs a PAT, create a dedicated token scoped to the required team, save it as a CI secret, restrict privileged workflows to trusted branches, and set a rotation date.
5. Keep Production and Preview credentials separate. Do not expose the CI secret to forked pull requests.
6. Every quarter, review members/roles, project assignments, PAT ownership/age/scope, OIDC trust policies, deployment bypass secrets, and integration access. Revoke anything without a current owner and purpose.

## Key takeaways

- Use team and project roles to grant only the access required for a person's task.
- Treat PATs and automation credentials as production secrets; scope them, store them securely, and review or expire them.
- Prefer OIDC or supported short-lived credentials over static long-lived keys when possible.
- Do not expose tokens to client code or untrusted CI branches.
- Revoke leaked tokens immediately and review every related access path.

## Official references

- [Vercel: Access Roles](https://vercel.com/docs/rbac/access-roles)
- [Vercel: Role-Based Access Control](https://vercel.com/docs/rbac)
- [Vercel: Project-Level Roles](https://vercel.com/docs/rbac/access-roles/project-level-roles)
- [Vercel: Managing Team Members](https://vercel.com/docs/rbac/managing-team-members)
- [Vercel: Access Groups](https://vercel.com/docs/rbac/access-groups)
- [Vercel: OpenID Connect Federation](https://vercel.com/docs/oidc)
- [Vercel: Vercel CLI for Azure Pipelines (PAT example)](https://vercel.com/docs/git/vercel-for-azure-pipelines)
- [Vercel: Creating Access Tokens](https://vercel.com/docs/accounts/access-tokens)
