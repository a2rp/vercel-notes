# Chapter 036: Securing Projects and Sensitive Data

## What you will learn

Hosting an application does not automatically make every application secure. Vercel provides platform protections and secret management, while your code still needs correct authentication, authorization, validation, and data handling. This chapter gives a practical security model for projects, secrets, Preview environments, logs, dependencies, and incident response.

## Security has multiple layers

Start with the idea of **defense in depth**. If one control fails, another should reduce the impact:

- Protect the Vercel account and team with strong authentication and least-privilege roles.
- Keep credentials outside source code and give each environment only the access it needs.
- Authenticate users and authorize each protected action in server-side code.
- Validate and constrain incoming data before using it in a database, file path, or external API.
- Use deployment protection, firewall rules, and rate limits where they help.
- Monitor deployment, runtime, and security signals, and know how to rotate credentials.

No single feature—TLS, a WAF, an environment variable, or a protected Preview—replaces the rest.

## Protect account and team access

Use a unique password or passkey and enable multi-factor authentication where available. Limit team roles to what each person needs. A developer who only needs to view a deployment should not automatically receive owner-level billing or secret-management permissions. Review team members and integration access periodically, especially when responsibilities change.

Use separate credentials for human users, CI automation, and external services. Prefer scoped, revocable tokens. Store CI secrets in the CI platform's secret store; do not paste them into workflow files. If a token can be restricted to a project, environment, or action, use that narrower scope.

## Store secrets correctly

Vercel environment variables are configured outside source code, can be scoped to environments, and are encrypted at rest. Current Vercel terminology includes **Config** for readable non-sensitive values and **Secret** for values that should not be readable after saving; the dashboard and CLI naming may evolve. Use Secret for passwords, API keys, database credentials, signing keys, and tokens. Verify the current UI and CLI documentation before applying commands.

```bash
# Illustrative CLI usage; check current Vercel CLI syntax before running.
vercel env add PAYMENT_API_KEY production --type secret
```

The exact command options can change. Avoid putting real secrets in shell history or command arguments if the shell or process list may expose them; prefer the dashboard or a secure prompt/secret manager. Do not run a command that prints values into a captured transcript.

Environment variables are available to code that can access the environment. A secret is not safe if your code logs it, returns it to the browser, embeds it in a public bundle, or sends it to an untrusted service. In Next.js, do not use a `NEXT_PUBLIC_` prefix for private credentials. Keep secret-reading modules server-only and avoid importing them into client components.

## Separate Development, Preview, and Production

Set different credentials and resources for Development, Preview, and Production. A Preview deployment should use a test payment account and synthetic data, not a live card processor and production customer records. Scope variables to only the environments that need them. If a shared team variable provides broader access than necessary, consider a project-scoped value.

When an environment variable changes, existing deployments do not automatically receive the new value; redeploy as required. Test the new value in the target environment. During rotation, a safe sequence is often: add the new credential, deploy code that uses it, verify requests succeed, then revoke the old credential. The exact order depends on whether the provider supports overlap.

Do not assume a protected Preview makes its data safe. Deployment Protection limits who can load the deployment URL; it does not isolate a database or keep a credential from Preview code. Use environment separation and least privilege.

## If a secret leaks

Treat a credential committed to Git, pasted into a log, exposed in a browser bundle, or shared in a public issue as compromised. Deleting the visible line is not enough: the value may remain in Git history, logs, or caches.

1. Revoke or rotate the exposed credential at the issuing provider.
2. Check for suspicious use and revoke related sessions or tokens where appropriate.
3. Update the Vercel Secret value for each affected environment and redeploy.
4. Remove the secret from source and history according to your repository's incident procedure; coordinate with collaborators before rewriting shared history.
5. Add secret scanning and review how the leak occurred.
6. Record impact and recovery steps without repeating the secret itself.

Never include the leaked value in the incident report or a command transcript while explaining what happened.

## Validate, authorize, and constrain input

Authentication answers “who is making this request?” Authorization answers “may this user perform this action on this resource?” Validate both for every server-side operation. Do not trust a client-provided `userId`, account ID, file path, role, or price as authoritative.

For example, instead of loading an order by a public ID and returning it to any signed-in user, query it in the context of the authenticated owner:

```ts
const user = await requireSignedInUser();
const order = await db.order.findFirst({
  where: { id: orderId, ownerId: user.id },
});

if (!order) {
  return Response.json({ error: "Not found" }, { status: 404 });
}
```

Use parameterized database queries or a safe ORM. Enforce size and content-type rules on uploads, validate redirect targets, and allowlist values that influence network calls. When fetching a user-supplied URL, defend against server-side request forgery by restricting protocols, hosts, redirects, and private IP ranges; a simple text check is not sufficient.

## Protect data in transit, at rest, and in logs

Use HTTPS for public sites and secure transport to databases and external providers. Vercel provides managed TLS for deployed domains, but external services and custom domains still need correct configuration. Avoid putting sensitive information in URL paths or query strings because URLs may appear in logs, browser history, referrers, or analytics.

Log request IDs, safe error categories, and timing—not passwords, authorization headers, session cookies, full payment payloads, private files, or unnecessary personal data. If logs or analytics are sent to an external system, apply the same data minimization and access controls there. Keep user-facing errors generic while preserving useful, access-controlled diagnostic context.

## Use platform controls as layers

Deployment Protection can restrict Preview access, and WAF rules can block or challenge suspicious traffic. Use rate limiting for endpoints that can be abused, such as login, password reset, or paid-generation APIs. These controls reduce exposure, but your application must still verify signed webhooks, enforce permissions, and limit business actions by user or tenant.

Choose security headers carefully. Content Security Policy, `X-Content-Type-Options`, `Referrer-Policy`, and frame restrictions can reduce certain risks, but a policy that is copied without testing may break the application. Start with a report-only CSP where suitable, inspect violations, and then enforce a tested policy.

## Dependencies and deployment supply chain

Review dependency updates and lockfiles. Use trusted packages, remove unused dependencies, and watch for security advisories. Protect the repository and deployment branch, require review for sensitive changes, and limit CI tokens. A compromised package or workflow can access build-time secrets, so give build jobs only the credentials they require and avoid printing environment values.

Use Preview deployments to test changes, but remember that Preview code may still access Preview secrets. Do not make a broad Preview database or production API key available simply because a reviewer needs to test a UI change.

## Security checklist before launch

- Team account has MFA/passkeys enabled and only necessary members have access.
- Secrets are stored as Secret values, scoped to the right environment, and absent from source/client bundles.
- Preview uses isolated data and test provider credentials.
- Protected API routes authenticate and authorize each resource access.
- Inputs, uploads, redirects, and external fetch destinations are validated.
- Webhooks verify provider signatures; public endpoints have suitable rate limits.
- Logs and analytics do not include secrets or unnecessary personal information.
- Dependencies and CI workflows are reviewed, and deploy permissions are limited.
- A rotation procedure and contact path exist for a leaked credential.

## Exercises (with answers)

1. **A secret was removed from the latest commit after being pushed to GitHub. Is it safe now?**
   **Answer:** No. It may remain in history, clones, CI logs, or caches. Revoke/rotate it first, then clean up history according to the team's process.

2. **Your Preview deployment is protected by Vercel Authentication. Can it safely use the Production database?**
   **Answer:** Not by default. Protection controls who can access the deployment URL, but Preview code and its users still interact with that configured database. Use isolated data and least-privilege credentials.

3. **A request contains `ownerId` in JSON. Should the server use that value to authorize an update?**
   **Answer:** No. Derive the caller's identity from the authenticated session and query/update the record with that authenticated owner or tenant context.

4. **A variable is encrypted at rest but printed with `console.log(process.env.API_KEY)`. Is it protected?**
   **Answer:** No. Encryption at rest does not prevent application code from exposing the value through logs. Remove the log, rotate the key if exposed, and review log access.

5. **Why should a webhook verify a signature even when the route has a hard-to-guess URL?**
   **Answer:** A secret URL can be leaked or guessed. The provider's signature authenticates the request body and helps reject forged calls.

## Challenge: secure a Preview deployment

Your app has a Preview signup page, a payment integration, and a user database. Create a concrete plan for protecting the preview, separating credentials/data, limiting access, and responding if the payment key appears in a client bundle.

### One possible solution

1. Enable Vercel Authentication for Preview deployments and grant access only to reviewers who need it. Leave Production scope intentionally configured and test the public domain.
2. Create Preview-specific payment sandbox credentials and an isolated database with synthetic data. Scope each variable to Preview only.
3. Keep credentials server-only; inspect the built client bundle to ensure no secret is included. Enforce authorization on all user and payment endpoints.
4. Add rate limits to signup and payment creation routes, verify payment webhooks with signatures, and log safe request IDs without card details.
5. If a payment key appears in the client bundle, revoke it at the provider immediately, issue a replacement, update the correct Vercel environment, and redeploy. Review provider activity and deployments for misuse.
6. Remove the exposed value from code and history, configure secret scanning, and test that the new key is absent from the browser bundle and runtime logs.

## Key takeaways

- Platform protections complement, but do not replace, secure application code.
- Keep secrets server-side, use Secret values, and scope them to the least environment and project access.
- Separate Preview resources from Production and rotate credentials immediately after exposure.
- Authenticate and authorize each request, validate all inputs, and minimize data in logs.
- Protect accounts, repositories, dependencies, and CI workflows as part of the deployment supply chain.

## Official references

- [Vercel: Environment variables](https://vercel.com/docs/environment-variables)
- [Vercel: Sensitive environment variables](https://vercel.com/docs/environment-variables/sensitive-environment-variables)
- [Vercel: Managing environment variables](https://vercel.com/docs/environment-variables/managing-environment-variables)
- [Vercel: Environment variable types—Config and Secret](https://vercel.com/changelog/environment-variables-now-use-config-and-secret-types)
- [Vercel CLI: Environment variables](https://vercel.com/docs/cli/env)
- [Vercel: Deployment Protection](https://vercel.com/docs/deployment-protection)
- [Vercel: Security](https://vercel.com/security)
