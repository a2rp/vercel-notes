# Chapter 025: Framework Caching and Incremental Static Regeneration

## What you will learn

This chapter explains how frameworks can cache data and pages on Vercel, and how Incremental Static Regeneration (ISR) refreshes a page without rebuilding the whole site. You will compare static generation, server rendering, and ISR; configure common Next.js patterns; trigger on-demand revalidation; and debug stale or unexpectedly uncached content. The concepts also apply to other frameworks supported by Vercel, although their configuration APIs differ.

## Start with the two questions

Caching is a decision to reuse a result. Before enabling it, answer two questions:

1. **What may be reused?** A public product description can often be shared. A user's private account page usually cannot.
2. **When does it become old enough to refresh?** A news article may be fine for a few minutes; a checkout price or seat count may need live validation.

Framework caching and CDN caching work together but are not the same thing. A framework may reuse fetched data while rendering, cache a rendered route, or regenerate static output. The CDN may then serve that output near a visitor. Use the framework's documented APIs to express intent; Vercel integrates supported framework behavior with its CDN and durable ISR cache. Avoid manually forcing low-level response headers until you understand how they interact with framework-managed caching.

## Static generation, dynamic rendering, and ISR

**Static generation** creates a page during the build. It is fast to serve and works well for content that changes infrequently. A rebuild is traditionally needed to change the generated page.

**Dynamic rendering** computes a response for a request. It is useful for personalized or frequently changing data, but can require more server work and add latency.

**ISR** combines static delivery with controlled refresh. A page is generated at build time or on a cache miss, then reused. After a configured interval or an explicit invalidation, a later request can continue receiving the previous page while the framework regenerates fresh output in the background. Once regeneration succeeds, later requests receive the updated version. This stale-while-revalidate behavior avoids making every visitor wait for a render.

Example: a catalog has 20,000 product pages. The application can pre-render popular products, generate less popular routes on demand, and refresh catalog data periodically. This avoids rebuilding every product page for each small content edit.

ISR is not the right answer for every page. A personalized dashboard needs user-specific data and careful private caching rules. A bank balance or a price that must be correct at the instant of purchase should be checked by the trusted server at the point of action, even if a cached product page displays an earlier estimate.

## Next.js App Router: time-based revalidation

Next.js APIs change across versions, so check the version installed in the project and its official documentation. In an App Router page or server-side data module, a fetch can declare a revalidation interval:

```ts
// app/products/page.tsx
type Product = { id: string; name: string; price: number };

export default async function ProductsPage() {
  const response = await fetch("https://api.example.test/products", {
    next: { revalidate: 300 }, // seconds: eligible to refresh after five minutes
  });

  if (!response.ok) {
    throw new Error("Could not load the product catalog");
  }

  const products: Product[] = await response.json();
  return (
    <main>
      <h1>Products</h1>
      <ul>
        {products.map((product) => (
          <li key={product.id}>{product.name}: ${product.price}</li>
        ))}
      </ul>
    </main>
  );
}
```

Here the five-minute value is a freshness target, not a promise that the very first request after exactly 300 seconds will block until fresh data is ready. ISR typically serves cached output while refresh occurs. Confirm the framework version's rules for how multiple fetches and route settings combine. Do not put a secret API key in a client component or in a URL that may be logged.

You can also set a route-segment default:

```ts
// app/blog/[slug]/page.tsx
export const revalidate = 600;

export default async function BlogPost({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;
  const post = await getPublicPost(slug);
  return <article><h1>{post.title}</h1><p>{post.body}</p></article>;
}
```

The `params` type and whether it is asynchronous depend on the Next.js version. Adapt the example to the installed version. The key idea is that the route declares an acceptable revalidation interval for cacheable output.

## Next.js Pages Router: `getStaticProps`

In a project using the Pages Router, `getStaticProps` can return a `revalidate` value:

```ts
export async function getStaticProps() {
  const products = await loadPublicProducts();

  return {
    props: { products },
    revalidate: 300,
  };
}
```

This asks Next.js to regenerate the page after the interval when a later request reaches it. If regeneration fails, the last successful output can remain available while the framework retries. Do not mix examples from the App Router and Pages Router without checking which router your route uses.

## On-demand revalidation after content changes

An interval is convenient when content changes on an approximate schedule. If a CMS knows exactly when an editor publishes an article, on-demand revalidation can refresh only the affected path or data tag.

For an App Router project, a server-only route handler could validate a webhook and then call a framework revalidation API:

```ts
// app/api/revalidate/route.ts (illustrative; adapt to your Next.js version)
import { revalidatePath, revalidateTag } from "next/cache";
import { timingSafeEqual } from "node:crypto";

export async function POST(request: Request) {
  const supplied = request.headers.get("x-webhook-secret") ?? "";
  const expected = process.env.CMS_WEBHOOK_SECRET ?? "";

  if (supplied.length !== expected.length ||
      !timingSafeEqual(Buffer.from(supplied), Buffer.from(expected))) {
    return Response.json({ error: "Unauthorized" }, { status: 401 });
  }

  const body = await request.json() as { slug?: string };
  if (!body.slug || !/^[a-z0-9-]+$/.test(body.slug)) {
    return Response.json({ error: "Invalid slug" }, { status: 400 });
  }

  revalidatePath(`/blog/${body.slug}`);
  // Tag APIs and cache profiles vary by Next.js version; verify current semantics.
  revalidateTag("blog-posts", "max");
  return Response.json({ revalidated: true });
}
```

This is a teaching example, not a complete webhook signature implementation. In production, verify the provider's signed raw request body using its recommended library; a shared header secret is weaker and may not match the CMS's signing scheme. Restrict which paths or tags can be invalidated, validate input, and keep the secret in server-side environment variables. Do not expose a public endpoint that lets anyone clear caches. Some framework versions require a cache profile argument for `revalidateTag`; consult the linked current documentation before copying the call.

For a Pages Router site, the `res.revalidate(path)` API is commonly used from a protected API route. Again, validate the request and follow the installed Next.js version's documentation.

## Cache tags and choosing a refresh boundary

Paths are easy to understand: an update to article `getting-started` invalidates `/blog/getting-started`. Tags are useful when multiple routes depend on the same data. For example, a product tag could be attached to a product detail page and a category listing. When that product changes, invalidate the associated tag using the framework's supported tag API.

Pick a boundary that reflects your content model. Invalidating every route on every change wastes regeneration work. Invalidating too narrowly can leave related pages stale. Keep a simple map such as “product edit → product detail + category listing” and test it with a preview deployment.

## What happens on Vercel

For supported frameworks, Vercel integrates framework-level ISR with its CDN, durable storage, and request handling. A cache hit can be served quickly; a miss or revalidation can invoke framework code to produce a replacement. Concurrent requests for the same uncached route may be collapsed to reduce duplicate work. The exact mechanics, persistence, regions, and usage accounting are platform behavior and can evolve, so consult current Vercel ISR documentation and project usage dashboards.

Test caching on a deployment, not only with local development. Local development often behaves differently from production caching, and the response headers shown to a browser may not expose every internal cache layer. Check the framework's debugging tools, Vercel request and function logs, and the current cache documentation. Avoid inferring correctness from one request: test a cold route, a warm route, a content update, and a failed regeneration.

## Common mistakes and safe practices

- **Caching personal responses publicly:** Never share one user's private response with other users. Use framework-supported dynamic/private behavior and verify cache settings.
- **Assuming revalidation is immediate:** Time-based ISR commonly refreshes after a later request, in the background. For publish events, use protected on-demand revalidation.
- **Using a TTL as a correctness guarantee:** A cached page can be old. Re-check important data in the trusted server action that performs a purchase or other critical operation.
- **Invalidating too much:** Refresh only the route or data group affected by a change.
- **Trusting an unauthenticated webhook:** Verify signatures and validate the payload before triggering revalidation.
- **Copying an outdated API example:** Framework APIs evolve. Match the example to the installed version and router.
- **Testing only the happy path:** Test failed API calls, failed regeneration, missing content, and requests immediately after an update.

## Exercises (with answers)

1. **A documentation page changes a few times per day. Would a short ISR interval or an on-demand CMS event be suitable?**
   **Answer:** Either can work. A moderate time interval is simpler if a delay is acceptable. On-demand revalidation makes the update visible sooner and avoids refreshing unchanged pages when the CMS can securely signal publication.

2. **A user profile page includes a private email address. Should it be shared through public ISR?**
   **Answer:** No. The response is user-specific. Use the framework's private/dynamic behavior and verify no shared cache can serve it to another visitor.

3. **Your product page refreshes but the category list still shows the old price. What should you inspect?**
   **Answer:** Check whether both pages depend on the same data cache/tag, whether the category route is cached separately, and whether the update invalidates every affected route or tag.

4. **Why validate and authenticate a revalidation endpoint?**
   **Answer:** Otherwise an attacker may repeatedly trigger expensive regeneration or invalidate content they do not control. Authentication, signature verification, input validation, and a narrow invalidation scope reduce that risk.

5. **Does a five-minute revalidation value guarantee every visitor sees data no older than five minutes?**
   **Answer:** No. Framework behavior, request timing, failed regeneration, and cache layers affect what is served. Treat the value as a refresh policy, and validate critical data at the point where correctness matters.

## Challenge: refresh a published article safely

Design a CMS publishing flow for `/blog/:slug`. The webhook should verify the CMS signature, reject a missing or malformed slug, invalidate only the article route and any shared blog listing data, and return a clear success response. Add tests for a valid publish event, an invalid signature, a malformed slug, and a CMS update whose page regeneration fails. Keep implementation details appropriate for the framework version in your project.

### One possible solution

1. Store the CMS signing secret as a server-only Vercel environment variable and configure it separately for preview and production.
2. Read the raw request body and verify the CMS's documented signature before parsing or trusting the payload.
3. Parse the event, allow only the expected publish event type, and validate `slug` against the application's slug rules.
4. Call `revalidatePath(`/blog/${slug}`)` and invalidate the shared blog-list tag using the current Next.js API and cache profile.
5. Return a small JSON response. Do not return the signing secret or private CMS payload.
6. In tests, assert that invalid signatures return 401 and perform no invalidation; malformed slugs return 400; a valid event invalidates only the intended route/tag; and regeneration errors leave a known-good page available or surface an observable failure according to framework behavior.
7. Deploy to a preview environment, publish a test article, and inspect the page and logs before enabling the production webhook.

## Key takeaways

- Framework caching describes how data or rendered routes may be reused; CDN caching is a related delivery layer.
- ISR refreshes generated content after a time interval or on-demand without requiring a full site rebuild.
- Next.js App Router and Pages Router use different APIs; confirm the installed version before applying examples.
- Protect invalidation endpoints, and scope invalidation to the data that actually changed.
- Cached output can be stale. Re-check critical or personalized data in the server-side operation that needs correctness.

## Official references

- [Vercel: Incremental Static Regeneration](https://vercel.com/docs/incremental-static-regeneration)
- [Vercel: Getting started with ISR](https://vercel.com/docs/incremental-static-regeneration/quickstart)
- [Vercel: ISR usage and pricing](https://vercel.com/docs/incremental-static-regeneration/limits-and-pricing)
- [Next.js: Revalidating data](https://nextjs.org/docs/app/getting-started/revalidating)
- [Next.js: `revalidatePath`](https://nextjs.org/docs/app/api-reference/functions/revalidatePath)
- [Next.js: `revalidateTag`](https://nextjs.org/docs/app/api-reference/functions/revalidateTag)
