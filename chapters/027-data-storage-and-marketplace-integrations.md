# Chapter 027: Data Storage and Marketplace Integrations

## What you will learn

Vercel deploys your application code, but most production applications also need durable data: user records, orders, sessions, uploaded files, or feature settings. This chapter helps you choose a storage type, understand how Vercel Marketplace integrations connect providers to projects, configure credentials safely, and avoid common serverless database problems. It does not assume one database vendor is best for every app.

## Separate the hosting platform from the data store

Your Vercel project hosts builds, server-side functions, and static assets. A database or storage provider may be a separate service connected to that project. The provider is responsible for its own data model, availability, backups, limits, and billing terms. Vercel can simplify discovery and configuration, but you still need to understand the provider and protect your data.

The Vercel Marketplace offers native integrations and connectable accounts. A native integration may let you provision a provider resource through Vercel and manage billing through the Vercel relationship. A connectable account links an existing account at an external provider. The exact setup and billing behavior depends on the integration. Read the provider's current terms, regions, plan limits, backup policy, and support model before putting important data there.

One important product-history note: Vercel Postgres and Vercel KV are no longer available as new first-party storage products. Current documentation directs new users to Marketplace providers. If you find an older tutorial that imports a legacy package or says to create Vercel Postgres, check the current Marketplace documentation before copying it.

## Match the data shape to a storage type

Choose the simplest storage that fits how the application reads and writes data:

| Need | Common fit | Why |
|---|---|---|
| Related records, transactions, constraints, and joins | Relational database such as Postgres | Tables and SQL model structured relationships well |
| Short-lived cache, counters, sessions, or rate limits | Key-value store such as Redis | Fast reads and simple key-based access |
| Flexible documents with changing fields | Document database such as MongoDB | Records can be stored as nested documents |
| Large user files, photos, and exports | Object storage such as Blob or an S3-compatible service | Designed for file bytes and object metadata |
| Small, frequently read feature settings | Edge Config or a similar low-latency config store | Reads can be close to the request, while writes are less frequent |
| Similarity search over embeddings | Vector database | Supports vector similarity operations |

These examples describe common fits, not strict rules. A relational database can store JSON, and a key-value store can support sophisticated features, but the choice should be driven by query patterns, consistency needs, latency, and operational requirements. Do not put large image files in ordinary relational rows simply because the database is already connected.

## Provision and connect a Marketplace resource

A typical workflow looks like this:

1. Open the Marketplace and compare provider options, regions, plans, and support.
2. Install or connect the integration in the correct Vercel team.
3. Create or select a provider resource, choosing a region near the functions that access it.
4. Connect the resource to the intended Vercel project and environments.
5. Review the environment variables added by the integration. Names vary by provider; examples include `DATABASE_URL` or a provider-specific URL.
6. Use the provider's SDK or database driver in server-side code, and test connection, migrations, and access from a Preview deployment before Production.

Vercel integrations can inject configuration values into project environments. This reduces manual copying, but those values are still secrets. Limit who can view them, keep them out of browser code and Git, and avoid printing them in logs. A value intended for a server function must not be exposed through a framework's public-variable prefix.

The CLI also supports managing Marketplace integrations. Commands evolve, so check `vercel integration --help` and the current CLI documentation. For example, the documented command family includes `vercel integration discover`, `vercel integration add`, and `vercel integration list`. Provisioning can create billable resources; inspect provider, plan, and team scope before running commands that create or subscribe to a product.

## Connect from server-side code

Use a server-only module to initialize a provider client from environment variables. A simplified Postgres example using a generic client might look like this:

```ts
// lib/db.ts — import only from server-side code
import "server-only";
import { Pool } from "pg";

const connectionString = process.env.DATABASE_URL;
if (!connectionString) {
  throw new Error("DATABASE_URL is not configured");
}

export const pool = new Pool({
  connectionString,
  // Configure SSL/pooling according to your provider's instructions.
  max: 5,
});
```

This is illustrative, not a universal production configuration. Some serverless Postgres providers require a specific serverless driver, pooled connection URL, transaction mode, or TLS setup. Follow the selected provider's connection instructions. Do not create a new unbounded pool for every request; serverless deployments can create many function instances and exhaust database connection limits. Use provider-supported pooling and conservative connection settings.

Call the database from server code, such as a server action or route handler, after validating the request and applying authorization. Never trust a client-provided user ID simply because it appears in a form. Authenticate the caller and derive permissions server-side.

## Keep environments and data separate

Preview deployments make it easy to test a branch, but a Preview should rarely write to the same production database as the live application. Configure separate credentials or separate databases for Development, Preview, and Production. Seed Preview data with synthetic or sanitized records. Avoid copying sensitive production data into a less-protected environment.

When a provider integration changes credentials or an environment variable, determine which environments were updated and whether a redeployment is needed for functions to receive the new value. Test a deployment after rotation, and revoke old credentials when safe. Use migrations to evolve schemas consistently; do not rely on a manual dashboard edit that is absent from the application history.

## Location, latency, and connection pooling

Every database query adds a network round trip. If a function runs far from its database, even a simple query can feel slow. Choose compatible regions and measure real requests. Moving a function closer to the user while leaving the database far away can make database calls worse. The right region balances user geography, provider availability, compliance requirements, and the app's dominant access path.

Serverless environments can scale to many function instances. Each instance that opens connections can contribute to the provider's connection count. Prefer a pooled connection endpoint or the provider's recommended serverless driver. Set sensible query timeouts and handle temporary connection errors. Use transactions for multi-step changes that must succeed together.

## Caching is not durable storage

A cache can reduce database load, but cached results may be stale or evicted. It is not automatically a backup or the source of truth. Keep durable records in the primary data store, and define invalidation or expiry when cached values change. A feature flag store is appropriate for configuration that should be read quickly; an order ledger needs durable transactional storage.

Similarly, framework data caching and a CDN can cache rendered responses or fetches, but they do not replace a database. Do not publicly cache a response containing private user records. See the preceding chapters on cache headers and ISR for cache freshness and privacy considerations.

## Backups, migrations, and operations

Before choosing a provider, ask how backups work, how long they are retained, whether point-in-time recovery is available, and how a restore is tested. A backup that has never been restored is an assumption, not a tested recovery plan. For important data, document who can initiate restore and how the application will be verified afterward.

Use version-controlled migrations and make schema changes in a staged manner. A safe rollout often adds a new nullable field, deploys code that can handle both old and new shapes, backfills data, and removes obsolete fields only after older code no longer needs them. Review destructive SQL carefully and take an appropriate backup before a production migration.

## Common mistakes

- **Following an old Vercel Postgres tutorial:** Check current product status and Marketplace alternatives.
- **Putting credentials in source code:** Use environment variables or provider secret management and keep them server-only.
- **Connecting every Preview to Production data:** Use separate environments and non-sensitive test records.
- **Opening too many database connections:** Use a pooler or serverless driver recommended by the provider.
- **Choosing only by dashboard convenience:** Compare data model, region, scaling, backups, support, and total cost.
- **Treating cache as permanent data:** Store authoritative records in a durable data store and plan invalidation.
- **Skipping restore testing:** Practice recovery with a safe test environment and document results.

## Exercises (with answers)

1. **An app stores users, invoices, and invoice line items with relationships. Which storage model is a strong starting point?**
   **Answer:** A relational database such as Postgres is a strong starting point because foreign keys, transactions, and SQL queries fit these relationships.

2. **You need to store customer profile photos. Should the raw photo bytes go in the relational database by default?**
   **Answer:** Usually no. Object storage is designed for file bytes. Store a stable object key or URL and relevant metadata in the relational database.

3. **A Preview deployment is using the live Production database. What should you change?**
   **Answer:** Configure a separate Preview database or isolated schema with synthetic/sanitized data, then scope the credentials to Preview.

4. **A serverless app starts hitting a database connection limit after traffic grows. What are two things to inspect?**
   **Answer:** Check whether each function instance creates its own pool and whether a provider-supported pooled endpoint or serverless driver is needed. Also inspect pool size, idle connections, and function concurrency.

5. **The team says, “We use Redis, so the data is backed up.” Is that enough?**
   **Answer:** No. A cache or Redis deployment may be configured with different durability guarantees. Check the provider's persistence and backup options and keep authoritative data in an appropriate durable store.

## Challenge: connect a database without exposing secrets

Plan a small notes app using a relational database. It has Development, Preview, and Production deployments. Document how you provision a provider integration, where each environment gets credentials, which code may access the database, how connections are pooled, and how schema changes are rolled out.

### One possible solution

1. Select a Marketplace Postgres provider after comparing regions, connection pooling, backups, recovery, pricing, and support.
2. Create isolated Development, Preview, and Production databases or provider-approved isolated resources. Do not seed them with raw personal data.
3. Connect the integration to the intended Vercel project and verify environment variable scope. Keep credentials out of client components, public-prefixed variables, Git, and logs.
4. Put database initialization in a server-only module using the provider's recommended driver and pooled connection string.
5. Authenticate and authorize every write on the server. Validate input and use parameterized queries or a safe ORM.
6. Commit migrations to the repository and apply them through a documented deploy process. Use backward-compatible changes where possible.
7. Test a Preview deployment, inspect logs for connection errors without printing credentials, and verify a restore procedure before relying on Production data.

## Key takeaways

- Vercel Marketplace integrations connect your project to third-party data services; provider behavior and terms still matter.
- Pick storage by data shape, query patterns, durability, latency, and recovery needs.
- Keep environment credentials private and separate Development, Preview, and Production data.
- Serverless database access requires attention to pooling, function region, and connection limits.
- Use backups, tested restores, and version-controlled migrations for important data.

## Official references

- [Vercel: Storage overview](https://vercel.com/docs/storage)
- [Vercel: Storage on the Marketplace](https://vercel.com/docs/marketplace-storage)
- [Vercel: Integrations overview](https://vercel.com/docs/integrations)
- [Vercel: Install a native integration](https://vercel.com/docs/integrations/install-an-integration)
- [Vercel: Postgres on Vercel and current Marketplace guidance](https://vercel.com/docs/postgres)
- [Vercel CLI: `integration` commands](https://vercel.com/docs/cli/integration)
- [Vercel: Environment variables](https://vercel.com/docs/environment-variables)
