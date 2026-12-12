# Chapter 041: Integrations and the Vercel Marketplace

Integrations connect a Vercel project or team with services such as a database, CMS, monitoring provider, AI service, or storage platform. Some integrations provision a service through Vercel; others connect an account you already have. This chapter explains how to choose, install, configure, and safely remove an integration without treating an installation as a substitute for understanding the provider.

## Learning goals

By the end, you should be able to:

- tell native Marketplace integrations from connectable accounts;
- check permissions, project scope, environment variables, and billing before installing;
- provision or connect an integration from the dashboard or CLI;
- distinguish integration resources from ordinary Vercel project settings;
- troubleshoot configuration and safely disconnect a provider.

## 1. What an integration connects

An integration is a managed connection between Vercel and another service. A CMS integration can help a site obtain content credentials; a database integration can provision a database and expose connection values; an observability integration can receive logs or events. Vercel describes two broad experiences in its [Integrations documentation](https://vercel.com/docs/integrations): **native integrations** and **connectable accounts**.

Native integrations can let you provision a provider product from the Vercel dashboard and may manage its billing through Vercel. Connectable accounts link Vercel to an account that already exists with the provider. They can provide setup information or environment variables while the provider continues to manage its own account and billing. The precise features differ by provider. Read the listing before installing instead of assuming every integration provisions a service or includes a free plan.

## 2. Evaluate before installing

Before selecting **Install**, answer these questions:

1. What problem does this integration solve, and which application or team needs it?
2. Does it request access to a single project or multiple projects?
3. Which API permissions does it need? Can read-only access satisfy your use case?
4. Does it create environment variables, resources, or a separate provider account?
5. Who bills you, what usage can cost money, and how do you stop the service?
6. Which environments should receive its credentials: development, preview, production, or a custom environment?

Vercel's [permissions reference](https://vercel.com/docs/integrations/install-an-integration/manage-integrations-reference) explains that integration permissions control access to Vercel APIs, and that read and write access are distinct. Prefer the smallest required scope. If an integration requests deployment write access, that is materially broader than simply reading project metadata. Team owners may be notified when an integration requests permission changes; review the change instead of accepting it automatically.

Also evaluate the provider itself: data location, retention, authentication, support, and migration path. Marketplace availability is not an independent security certification or a guarantee that a provider fits your compliance needs.

## 3. Install, connect, and provision

The exact dashboard flow depends on the integration, but a typical setup looks like this:

1. Open the Marketplace listing and review features, permissions, pricing, and provider terms.
2. Choose the correct personal or team scope.
3. Select the project or projects that should be connected.
4. Authorize the provider account when requested, or choose a product/resource to provision.
5. Select the environments that need the connection, if the integration offers environment selection.
6. Follow the provider's setup instructions and verify the resulting project configuration.
7. Deploy or restart local development where necessary so the application can consume updated configuration.

An integration may add environment variables to the Vercel project. Treat these as credentials: inspect variable names and target environments, do not print values, and never commit copied secrets. If a database is only used by production, avoid unnecessarily copying its production credential into every Preview deployment. Where Preview needs realistic data, use a separate test database.

## 4. Marketplace tasks from the CLI

Vercel provides integration commands for browsing, adding, listing, and removing Marketplace integrations. The current [CLI integration reference](https://vercel.com/docs/cli/integration) includes commands such as:

```sh
# Browse available integrations
vercel integration discover

# See installed integrations/resources
vercel integration list

# Read setup instructions for an integration slug
vercel integration guide neon
```

The exact flow may be interactive and provider-specific. The CLI can also provision resources with `vercel integration add <slug>` where supported. Some commands synchronize environment variables after installation; check the prompts and flags before scripting it. Never place provider secrets in shell history or a committed command file. Confirm the active team and project before installation so the resource is not attached to the wrong scope.

## 5. Environment variables and application code

Installing an integration does not automatically make the application code correct. The app must use the documented SDK or API, read the expected environment variable names, handle connection errors, and apply appropriate authentication and input validation. Some integrations can add variables to Vercel; local development may need a fresh environment pull or a provider's local setup process.

For example, an application could read a database URL from server-side configuration:

```js
const databaseUrl = process.env.DATABASE_URL;

if (!databaseUrl) {
  throw new Error("DATABASE_URL is missing for this environment");
}

// Pass databaseUrl to a server-side database client.
// Do not expose it through a public client bundle or return it from an API route.
```

The code above only illustrates where the value is read. Use the provider's official library, connection pool recommendations, and server/runtime guidance. The secret should stay on the server; a public framework variable prefix usually means it may be included in browser code.

## 6. Billing, ownership, and removal

Native integrations may have a product or billing relationship managed through Vercel; connectable-account services may bill directly through the provider. Read the listing and account settings to determine the actual arrangement. Monitor usage after initial deployment, especially when background jobs, previews, or high traffic can create usage.

Before removing an integration, check what depends on it:

- application code and environment variables;
- resources such as databases, buckets, or indexes;
- production traffic and scheduled jobs;
- backups, export procedures, or provider-side data retention;
- subscription, invoices, or pending usage charges.

Removing an integration connection may not delete data or cancel every provider-side resource. Follow both Vercel's and the provider's removal instructions. If a credential may have been exposed, rotate it at the provider and update all affected environments.

## Exercises and answers

1. What is the basic difference between a native integration and a connectable account?
2. An integration requests deployment read/write access but your team only needs it to display project names. What should you do?
3. A database integration added a server credential to Preview and Production. Why might separate resources be safer?
4. Does deleting an integration from Vercel guarantee that the provider has deleted the database and canceled billing?
5. Where should you check the active project and team before using an integration CLI command?

### Answers

1. A native integration can offer provider products to provision through Vercel and may use Vercel-managed billing. A connectable account links an existing provider account. The listing determines the actual behavior.
2. Review the permission request and ask whether a read-only or narrower scope is available. Do not grant write access that is not needed.
3. Preview code and contributors may be less trusted than production. A separate Preview database limits accidental writes to production and can use test data.
4. No. Integration removal can disconnect Vercel while provider resources, data, or charges remain. Check and clean up provider-side resources and billing separately.
5. Confirm the linked project, team scope, and CLI command help. Use explicit project/team selection in automation rather than relying on ambient defaults.

## Challenge: add a CMS safely

Your marketing site needs a CMS. Editors publish content, and the site reads it at build time. Propose an integration plan covering evaluation, access scope, environments, secrets, deployment, and removal.

### Sample solution

Compare the CMS Marketplace listing with direct account connection, review requested permissions and billing, and verify that the provider meets the team's data and retention needs. Connect only the marketing project. Store the CMS token server-side and grant only content-reading access if that is sufficient. Use a Preview token or test space for Preview deployments and the production token only for Production. Configure a content publish event to trigger the site's rebuild only if the chosen CMS and deployment workflow require it. Verify the integration-generated variables without displaying their values, test a Preview deployment, then publish to Production. Document who owns the CMS, how to rotate tokens, how to export content, and how to disconnect Vercel without leaving an unwanted subscription or resource behind.

## Official references

- [Vercel Integrations overview](https://vercel.com/docs/integrations)
- [Install an integration](https://vercel.com/docs/integrations/install-an-integration)
- [Integration permissions and access](https://vercel.com/docs/integrations/install-an-integration/manage-integrations-reference)
- [Vercel CLI integration commands](https://vercel.com/docs/cli/integration)
- [Environment variables](https://vercel.com/docs/environment-variables)
