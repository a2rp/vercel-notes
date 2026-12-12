# Chapter 044: Testing, Quality Checks, and Release Readiness

A deployment can compile successfully and still contain a broken route, an inaccessible interaction, or a performance regression. A reliable release process checks the application at several levels: tests before deployment, smoke tests against the actual deployment, and explicit release checks before production traffic moves. This chapter explains how to build a practical quality gate around Vercel deployments.

## Learning goals

You will learn to organize tests by purpose, run checks against Preview deployments, use Vercel Deployment Checks where appropriate, separate build success from release approval, and prepare a concise go-live checklist.

## 1. A quality gate has layers

No single test proves that an application is ready for users. Use layers that catch different failures:

| Layer | Example | Typical failure caught |
|---|---|---|
| Static checks | lint, type checking | unsafe or inconsistent code |
| Unit tests | validate a pricing function | incorrect small logic |
| Integration tests | exercise an API and test database | broken service wiring |
| Build check | run the production build | missing imports or build-time errors |
| Preview smoke test | request important pages | bad deployment configuration or missing route |
| End-to-end test | complete a checkout in a safe test environment | broken user journey |
| Human review | visual, accessibility, product review | issues automated checks do not understand |

Run inexpensive checks early and repeat the critical checks on the final deployment candidate. Use test accounts and non-production services for tests that create data or send messages. Never let a test purchase, email, or destructive database operation run against live production services unintentionally.

## 2. Validate a Preview deployment

Vercel's Git integration can create a Preview deployment for a branch or pull request. Use the URL associated with the latest commit under review. A Preview test should verify the pages and APIs that matter, not only the homepage. For a small site, a smoke test might request a few expected paths and require successful status codes:

```sh
curl --fail --silent --show-error https://preview-example.vercel.app/
curl --fail --silent --show-error https://preview-example.vercel.app/pricing
curl --fail --silent --show-error https://preview-example.vercel.app/api/health
```

These checks only confirm an HTTP response succeeded. They do not prove content correctness, accessibility, or that a real user journey works. Add assertions for critical page content, test browser interactions with an end-to-end tool, and inspect responsive behavior. When a test needs a deployment-protection bypass, store the required credential in CI secrets and never place it in a public URL or log.

### Keep tests meaningful

Prefer tests that confirm behavior a user depends on. Examples include a logged-out user being redirected to sign-in, a form showing a useful error for invalid input, and a successful purchase using a payment provider's test mode. Avoid checks that simply restate implementation details, such as asserting that an internal variable has a particular name.

## 3. Vercel Deployment Checks

Vercel [Deployment Checks](https://vercel.com/docs/deployment-checks) can gate the release of a production build until selected checks pass. This supports a workflow where a production deployment is built, verified, and only then promoted to production domains. The exact prerequisites and supported check types depend on current project configuration and plan.

Checks can include Git provider statuses and selected CI results; Vercel also documents a Checks API for integrations that create checks against deployments. A check should have a clear name, useful outcome details, and an owner. Do not create a required check that has no reliable process for reporting success or failure: a stuck or ambiguous required check can block releases indefinitely.

A typical release sequence is:

1. A commit reaches the production branch.
2. Vercel creates a production deployment candidate.
3. Automated checks inspect the deployment and report status.
4. Required checks pass.
5. The deployment is promoted to production.
6. A post-release smoke check confirms the live domain behaves as expected.

This separates **build** from **release**. It can be useful for teams that need verification on the exact artifact before users receive it.

## 4. Avoid conflicting check systems

GitHub branch protection, repository rulesets, Vercel Deployment Checks, and custom GitHub Actions may all report statuses. Vercel documents possible check-run collisions and race conditions with some combinations of GitHub branch protection and Deployment Checks. Before requiring the same check in multiple systems, decide which system owns merge approval and which owns deployment promotion. Test the full workflow on a non-critical project or branch.

Give checks unique, stable names. Make sure that every path—success, failure, cancellation, and skipped test—produces an understandable result. If a check is skipped because a package or path did not change, confirm that the skip is actually safe for the current change.

## 5. Release readiness checklist

Before promotion, confirm the following items relevant to your application:

- the deployment was built from the reviewed commit;
- required lint, type, unit, integration, and end-to-end checks passed;
- important Preview routes load and key interactions work;
- Production environment variables are present and scoped correctly;
- secrets and access controls have been reviewed;
- the custom domain points to the intended production project;
- caching, error monitoring, and rollback steps are understood;
- product, design, security, or accessibility review has happened where required;
- someone owns post-release monitoring and can respond to an incident.

Not every project needs every test category. The checklist should match the risk of the feature. A static copy edit may need a quick content review; a payment or authentication change deserves wider tests and an explicit owner.

## 6. After release

The release is not finished at “deployment ready.” Open the production URL, verify the main user path, inspect runtime errors and performance, and watch for unexpected traffic or error changes. If the release has a serious regression, use the documented rollback or promotion process from the previous stable deployment. Record the incident and add a test or checklist item that would have caught it.

## Exercises and answers

1. A production build passes. Does this prove that the checkout flow works? Why or why not?
2. What is the difference between a Preview smoke test and an end-to-end test?
3. Why might Deployment Checks be useful after the build has succeeded?
4. What should you investigate if a required deployment check remains pending forever?
5. Name three useful checks before promoting a payment-related change.

### Answers

1. No. A successful build only shows that the configured build completed. The checkout may still fail at runtime, use incorrect environment variables, or have a broken user interaction.
2. A smoke test checks a small number of basic availability conditions, often HTTP responses. An end-to-end test drives a broader user journey and asserts its behavior.
3. They can hold the production release until the built candidate passes required checks, separating artifact creation from promotion to users.
4. Check whether the test runner ran, whether it can report back to the right deployment, whether permissions or webhook delivery failed, and whether a skipped/canceled path left the status unresolved.
5. Run payment tests in provider test mode, verify authentication and authorization, test success and failure paths, confirm environment variables target the correct environment, and review the Preview journey. Any three are valid.

## Challenge: release a high-risk billing change

Plan the quality gate for a change that alters subscription renewal behavior. Include pre-merge checks, Preview validation, deployment checks, production verification, and a rollback signal.

### Sample solution

Before merge, run lint/type checks, unit tests for proration and date boundaries, integration tests using a payment provider's test mode, and regression tests for cancel/renew behavior. Deploy the pull request to Preview with test credentials and a safe test database, then exercise the complete renewal journey and review the generated invoices without charging a real customer. Require the CI test status and relevant Vercel deployment checks before production promotion. Release during a staffed window, verify a test account or non-billing health signal, watch error rates and provider events, and keep the previous known-good deployment available. Define a rollback or feature-flag disable condition in advance, such as duplicate charges, failed renewals above a threshold, or incorrect invoice totals.

## Official references

- [Vercel Deployment Checks](https://vercel.com/docs/deployment-checks)
- [Working with Vercel Checks](https://vercel.com/docs/checks)
- [Checks API](https://vercel.com/docs/checks/checks-api)
- [Vercel production checklist](https://vercel.com/docs/production-checklist)
- [Testing a Preview before promoting it](https://vercel.com/docs/deployments/promote-preview-to-production)
