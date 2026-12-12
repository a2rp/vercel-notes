# Chapter 046: Capstone — From Git Commit to Production

This capstone combines the ideas from the course into one realistic release. You will take a small web application from a Git branch to a reviewed Preview, then release it safely to Production and verify the result. The capstone is a planning and practice exercise; run commands against a test project before adapting them to a real service.

## Scenario

You are building **Trail Notes**, a small site where people can browse public hiking articles and submit a contact form. The frontend is a Git repository. The application has a server-side function for the form and reads a public article feed from a CMS. The team wants every pull request to have a Preview, production releases to be reviewed, secrets to stay private, and a clear rollback path.

## Capstone outcomes

When finished, you should be able to show:

- a connected Vercel project with the intended production branch;
- a Preview deployment for a pull request;
- correct environment-variable separation for Preview and Production;
- useful automated and human review checks;
- a Production release with the expected domain;
- a post-release verification and rollback plan.

## Phase 1: Prepare the repository

Before connecting or deploying, confirm the repository has a lockfile, a working local build, and no committed secrets. Keep the application root clear. If the repository is a monorepo, identify which directory contains the app's package manifest and configure the project root accordingly.

Example local checks for a Node project using npm:

```sh
npm ci
npm run lint
npm test
npm run build
```

Use the package manager and scripts that your project actually defines. A test that does not exist should not be copied as a required gate. Confirm the code reads the CMS credential only in server-side code, validates contact-form input, and gives useful error responses without exposing stack traces.

## Phase 2: Connect Vercel and configure environments

Import the repository into Vercel and verify the selected framework, root directory, install command, build command, and output settings. Select the branch intended for Production, often `main`. Pushes to working branches or pull requests should produce Preview deployments; changes reaching the configured production branch should follow the production workflow selected by the team.

Configure environment values with distinct purposes:

| Variable | Development | Preview | Production |
|---|---|---|---|
| `CMS_READ_TOKEN` | local/test token | staging CMS token | production read-only token |
| `CONTACT_DESTINATION` | test inbox | test inbox | support inbox |
| `PUBLIC_SITE_URL` | local URL | Preview URL or configured value | canonical production URL |

The names above are examples, not Vercel-reserved variables. Set each value in the correct environment, do not prefix server secrets with a public framework prefix, and do not commit `.env.local`. If Preview needs data, point it to a staging CMS or non-sensitive sample content.

## Phase 3: Create and review a Preview

Create a branch such as `feature/contact-form`, make a small change, and open a pull request. Vercel should create a Preview URL associated with the commit. Test the URL as a reviewer would:

1. Load the home page and an article route.
2. Open the contact form at a narrow and wide viewport.
3. Submit invalid values and confirm the page gives clear feedback.
4. Submit valid values using a test destination only.
5. Check a missing article route and verify its not-found behavior.
6. Inspect browser console and runtime logs for errors.
7. Confirm no production-only data or secrets are exposed.

Use the toolbar or pull-request comments to describe visual issues with the route, viewport, observed behavior, and expected behavior. Make a fix, push it, and review the new Preview rather than relying on the older deployment URL.

## Phase 4: Add quality checks

Add checks that target meaningful behavior. At minimum, run lint or type checks if the project uses them, tests for form validation, and a production build. Add a smoke test for important routes. If using end-to-end testing, run it against the Preview with non-production credentials.

Example smoke-test idea:

```text
GET /             → expect successful response and page title
GET /articles/... → expect article content
GET /api/health   → expect a safe health response
POST /api/contact → invalid input should be rejected
```

Use Vercel Deployment Checks or your CI provider to require the checks appropriate to the team. Do not require a check until it consistently reports success, failure, and cancellation. For sensitive production releases, ensure the check applies to the exact candidate being released.

## Phase 5: Prepare the production release

Before merging, verify the pull request's latest commit is the one reviewed. Confirm the Production environment contains the correct CMS token and contact destination, the domain is assigned to the expected project, and no sensitive variables are exposed to client code. Check project access, deployment protection, caching behavior, rate limits for the contact endpoint, and monitoring ownership.

If the team uses automatic production deployment on merge, merge only after required review and checks pass. If using staged production builds or Deployment Checks, follow the team's documented release procedure. Vercel can promote deployments using dashboard or CLI workflows; promotion behavior can differ depending on whether the deployment is a Preview or a staged Production build. Consult the current [promotion guide](https://vercel.com/docs/deployments/promote-preview-to-production) before performing the production action.

## Phase 6: Verify after release

After the Production deployment reports Ready:

- open the canonical domain, not only the generated deployment URL;
- confirm the home and article routes load over HTTPS;
- submit a safe contact-form test that will not spam a real recipient;
- inspect recent Production errors and function logs;
- check analytics and performance for an obvious regression;
- confirm redirects and cache behavior match expectations.

Record the commit SHA, deployment URL or ID, who approved it, and the verification result. Assign someone to watch for issues during the release window. A successful build does not prove that DNS, runtime credentials, or external services are working.

## Phase 7: Roll back and learn

Define the rollback signal before release. For example, roll back if the contact endpoint returns persistent server errors, article pages are broadly unavailable, or the canonical domain serves the wrong project. Vercel supports instant rollback to an eligible prior Production deployment. A rollback changes which deployment serves traffic; it does not necessarily rebuild old source or reverse external database changes. If a release included a schema migration or data mutation, plan a separate compatible recovery.

After rollback, verify that the old version serves traffic, identify the faulty change, and fix it in Git. A later push or promotion should restore the intended automatic production flow according to the project's configuration. Keep a short incident note with cause, impact, recovery, and one prevention step.

## Deliverable checklist

- [ ] Repository builds locally with its lockfile.
- [ ] Vercel project is linked to the intended repository and root directory.
- [ ] Production branch is explicit and correct.
- [ ] Preview and Production variables use suitable separate credentials.
- [ ] A pull request creates an accessible Preview.
- [ ] Automated checks cover meaningful failure cases.
- [ ] Review feedback was resolved against the latest Preview.
- [ ] Production domain and security settings were checked.
- [ ] Post-release smoke checks and monitoring owner are defined.
- [ ] Rollback steps and data-migration limitations are documented.

## Exercises and answers

1. Why should the Preview contact form use a test inbox?
2. A pull request's newest commit has not been reviewed, but an earlier commit passed checks. Is it ready to merge?
3. What is one difference between rolling back an application deployment and reversing a database migration?
4. The generated deployment URL works but the production domain shows another project. What should you check?
5. Name three items to record after the release.

### Answers

1. It prevents review tests from sending messages to real users or creating unwanted production side effects.
2. No. Review and checks should apply to the exact latest candidate; new commits can change behavior after earlier checks passed.
3. A deployment rollback changes the version receiving traffic, while a database migration may have changed persistent data or schema that an old application version cannot safely use. Database recovery needs its own plan.
4. Verify domain assignment to the correct project/deployment, DNS records, certificate status, and whether the production deployment is Ready.
5. Record the commit SHA, deployment URL/ID, approval, checks, smoke-test result, or monitoring owner. Any three are acceptable.

## Final challenge: adapt the capstone

Replace Trail Notes with an application you know. Write one paragraph for each phase: repository preparation, environment separation, Preview review, required checks, production release, post-release verification, and rollback. Include one risk that is unique to your application and how you will test it safely.

### Sample solution

For an online booking app, I would verify the repository's lockfile, build, and booking tests before connecting it to the Vercel project. Preview would use a sandbox booking provider and test database, while Production would receive separate credentials through project environment settings. Pull requests would get Preview URLs, automated checks would cover date validation and duplicate submissions, and a reviewer would test the booking journey with a sandbox account. The release would require all checks and approval, then be verified on the real domain with a non-billable test path. I would watch booking errors and provider webhooks after release. The unique risk is accidentally creating a real reservation, so all Preview tests must use sandbox credentials and production verification must use a specifically designed safe test account or read-only checks. If booking failures spike, I would restore the previous deployment and separately inspect any reservations already created.

## Official references

- [Vercel production checklist](https://vercel.com/docs/production-checklist)
- [Preview-to-Production promotion](https://vercel.com/docs/deployments/promote-preview-to-production)
- [Instant rollback](https://vercel.com/docs/instant-rollback)
- [Environment variables](https://vercel.com/docs/environment-variables)
- [Deployment Checks](https://vercel.com/docs/deployment-checks)
