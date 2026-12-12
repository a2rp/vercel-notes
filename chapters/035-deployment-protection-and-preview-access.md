# Chapter 035: Deployment Protection and Preview Access

## What you will learn

Preview deployments let a team review a change before it becomes Production. A preview may contain unfinished features, test data, or internal pages, so teams need to control who can open it. This chapter explains Deployment Protection, Vercel Authentication, password protection, shareable links, automation bypass, environment scope, and safe ways to troubleshoot access.

## Why protect a preview?

A deployment URL is still a website. If it is publicly reachable, anyone who discovers or receives the URL may be able to view it. A preview could reveal an unreleased feature, a test tenant, a staging integration, or information that should not be public. Deployment Protection puts an access check in front of the deployment before the request reaches the application.

Protection is separate from your app's own sign-in. Vercel Authentication controls who may reach the deployment. Your application authentication controls which user may access a particular account, record, or action after the app loads. A protected preview does not remove the need for application authorization, and an application login does not make every preview URL private by itself.

## Protection methods and scope

Vercel provides several protection methods. Availability can depend on plan and current product configuration:

- **Vercel Authentication:** Users sign in to Vercel and need suitable access to the project/deployment.
- **Password Protection:** A visitor needs the configured password. Plan availability and pricing may vary.
- **Trusted IPs:** Restrict access to approved network addresses where supported.
- **Shareable Links:** Grant access to a specific preview through a controlled sharing link that bypasses some deployment checks.
- **Automation bypass:** A secret allows authorized automated tests or monitoring to access a protected deployment.

Protection scope answers which URLs are covered. Common choices include standard protection (typically previews and deployment URLs while production domains remain public) and all-deployments protection (including production URLs). The exact labels and plan availability have changed over time; check the project's current Deployment Protection settings and official documentation before relying on a scope.

If you protect a public Production domain, confirm that customer traffic is intended to authenticate at the deployment layer. Accidentally enabling protection for the main site can appear as an outage to visitors. Use review and rollback controls before applying a scope change.

## Vercel Authentication for team previews

Vercel Authentication is useful when the reviewers are already members of the Vercel team. A visitor signs in and Vercel checks whether their account has sufficient access. If they lack access, they can request it, and an authorized team member can approve or deny the request.

This is convenient for internal product reviews, QA environments, and development previews. It is less convenient for a client or external tester who does not need to join your Vercel team. For external reviewers, use the appropriate shareable link or password method if available, and share it only with the intended audience.

Deployment Protection is checked before application routing and can affect requests that would otherwise reach middleware or functions. If a protected request returns an authentication page, first confirm that the requester is expected to have access; then check the project's protection scope and access grants.

## Share one preview with an external reviewer

The deployment Share flow can grant access to individual users or create a shareable link, depending on project settings. A shareable link is convenient for feedback on a specific branch deployment, but anyone who obtains the link may gain its intended access. Treat it like a credential:

1. Open the specific Preview deployment, not an unrelated Production deployment.
2. Use the Share control and choose the narrowest available access option.
3. Send the link through a private channel to the intended reviewer.
4. Set an expiration or review date if the product supports it; otherwise revoke the link when the review ends.
5. Remove individual grants that are no longer needed.

Some shareable links allow a reviewer to view the deployment without being a team member; commenting may require a Vercel account. Confirm the current behavior in the Share dialog. Do not post protected links in a public issue, repository, or broad chat.

## Allow CI and browser tests to access a protected deployment

Automated end-to-end tests may need to visit a protected Preview deployment. Vercel's Protection Bypass for Automation provides a project secret for this purpose. The platform can expose a selected secret as `VERCEL_AUTOMATION_BYPASS_SECRET`; the request uses the documented bypass mechanism so CI can reach a protected deployment.

Treat the bypass secret like a password with broad access to that project's deployments:

- Store it as a protected CI secret, not in a repository file or public build output.
- Limit which CI jobs and maintainers can read it.
- Use separate secrets for independent tools where that improves revocation and audit.
- Rotate or revoke it when a workflow is removed or the secret is suspected to be exposed.
- Do not put it in client-side JavaScript, screenshots, issue comments, or test artifacts.

The bypass does not override every attack mitigation. Some DDoS blocks, attack-time rate limits, and challenges remain active. If tests still fail, inspect the response and protection settings instead of repeatedly exposing the secret.

Illustrative GitHub Actions configuration (the exact header/query mechanism must follow the current Vercel bypass documentation):

```yaml
jobs:
  e2e:
    runs-on: ubuntu-latest
    steps:
      - name: Run browser tests
        env:
          VERCEL_AUTOMATION_BYPASS_SECRET: ${{ secrets.VERCEL_AUTOMATION_BYPASS_SECRET }}
          PREVIEW_URL: ${{ vars.PREVIEW_URL }}
        run: pnpm exec playwright test
```

The test code or setup layer must apply the documented bypass to requests; simply defining an environment variable does not automatically modify every browser request. Keep the preview URL in a non-secret variable if it is safe to expose, and keep the bypass secret in the secret store.

## Preview data and environment variables

Protection controls access to the deployment URL, but it does not make Production data safe to use in Preview. Use Preview-scoped environment variables and isolated test resources. Avoid using real customer records or live payment credentials in an external preview. A password-protected preview can still leak data to anyone who receives the password.

Ensure that Preview and Production integrations have separate API keys where possible. Rotate any credential that may have been exposed through a public preview, build output, or client bundle. Keep secrets server-side and apply application-level test-account authorization.

## CORS and unprotected preflight requests

Some cross-origin requests begin with an `OPTIONS` preflight. Deployment Protection may block that request before application code can respond, causing a browser CORS error even when the later method should be allowed. Vercel offers an OPTIONS allowlist mechanism for supported cases. Configure it narrowly to permit only the needed preflight path/method/header combinations, and continue enforcing authentication and authorization on the actual request. An allowed preflight does not grant access to the protected resource.

Do not solve a CORS issue by making the entire deployment public. First identify whether the blocked request is `OPTIONS`, confirm the target origin and headers, and use the documented protection exception only for the preflight behavior that is required.

## Troubleshooting access

If a reviewer sees an authentication wall or a 401/403 page:

1. Confirm the URL belongs to the intended project and deployment.
2. Check whether the project protects Preview, all deployments, or a particular environment.
3. Verify the reviewer has team access, an individual grant, password, or a valid share link.
4. Check that the share link has not been revoked and is scoped to the deployment they are reviewing.
5. For automated tests, confirm the correct bypass secret is active in CI and applied according to current docs.
6. Inspect whether a firewall, bot rule, or WAF challenge is also blocking the request.
7. Check the deployment's logs and access settings without copying secrets into public reports.

If a previously public deployment suddenly asks for login, a project or team protection setting may have changed. Review the audit/configuration history and communicate the intended audience before changing it back.

## Common mistakes

- **Treating a preview URL as secret:** URLs can be forwarded or discovered; configure explicit protection.
- **Making Production private by accident:** Verify the protection scope before applying a change.
- **Sharing a bypass secret instead of a link:** Automation secrets can grant broad access; use share links for human reviewers.
- **Putting bypass credentials in frontend code:** Keep them in CI secret storage and server-side contexts.
- **Using real customer data in a protected preview:** Use isolated, synthetic, or sanitized data.
- **Disabling app authorization because Vercel auth is enabled:** Deployment access and record-level permissions solve different problems.
- **Fixing preflight by disabling all protection:** Allow only the necessary OPTIONS behavior and protect the actual request.

## Exercises (with answers)

1. **Your company wants employees to review branch previews, while the public production site remains open. Which protection scope is a likely fit?**
   **Answer:** Standard protection for previews/deployment URLs, with production domains left public, after verifying the current scope labels and settings.

2. **A contractor needs to review one preview but should not join the Vercel team. What could you use?**
   **Answer:** A narrowly scoped shareable link or password-protected deployment, depending on available plan and access requirements. Revoke it after the review.

3. **Why is a CI bypass token not a suitable way to share a preview with a client?**
   **Answer:** It is a secret intended for automation and may authorize access broadly across the project. Use a reviewer-specific sharing method.

4. **The preflight OPTIONS request is blocked. Does allowlisting OPTIONS mean the later POST is authorized?**
   **Answer:** No. It only allows the browser's preflight path. The POST must still pass deployment and application authentication/authorization.

5. **A preview is protected, but it uses a live payment key and real customer database. Is the setup safe?**
   **Answer:** No. Protection does not isolate data or provider credentials. Use separate Preview credentials and safe test data.

## Challenge: create a safe review flow

Set up a process for a developer to deploy a Preview, two internal reviewers to access it, and a CI browser test to run against it. Production must remain publicly available. Document access, test data, secret handling, and cleanup.

### One possible solution

1. Configure the current standard protection scope to protect Preview and deployment URLs while leaving the production domain public. Verify this with a logged-out browser and the Production domain.
2. Grant the two reviewers the minimum access needed, either through Vercel team roles or individual deployment access. Use a revocable share link only if their account setup requires it.
3. Give Preview its own database and API credentials with synthetic test data. Never copy Production secrets into Preview.
4. Create a dedicated automation bypass secret for CI, store it in GitHub Actions secrets, and have the test setup apply Vercel's documented bypass mechanism.
5. Run browser tests, inspect the access logs and test output, and ensure the secret is masked.
6. Remove temporary reviewer grants or share links after review, and rotate/revoke the CI secret if workflow ownership changes.
7. Keep an audit note of the scope and confirm that app-level authorization remains active inside the deployment.

## Key takeaways

- Deployment Protection controls access to a deployment URL; application auth still protects app data and actions.
- Choose a protection scope carefully so Preview access is restricted without accidentally blocking Production.
- Share human previews through narrow, revocable grants or share links; keep automation bypass secrets in CI secret storage.
- Use isolated Preview credentials and synthetic data.
- Check current feature availability and exact bypass behavior in Vercel's live documentation.

## Official references

- [Vercel: Deployment Protection](https://vercel.com/docs/deployment-protection)
- [Vercel: Vercel Authentication](https://vercel.com/docs/deployment-protection/methods-to-protect-deployments/vercel-authentication)
- [Vercel: Password Protection](https://vercel.com/docs/deployment-protection/methods-to-protect-deployments/password-protection)
- [Vercel: Sharing a Preview Deployment](https://vercel.com/docs/deployments/sharing-deployments)
- [Vercel: Shareable Links](https://vercel.com/docs/deployment-protection/methods-to-bypass-deployment-protection/sharable-links)
- [Vercel: Protection Bypass for Automation](https://vercel.com/docs/deployment-protection/methods-to-bypass-deployment-protection/protection-bypass-automation)
- [Vercel: Deployment Protection bypass methods](https://vercel.com/docs/deployment-protection/methods-to-bypass-deployment-protection)
