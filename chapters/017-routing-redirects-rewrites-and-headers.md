# Chapter 017: Routing, Redirects, Rewrites, and Headers

## What you will learn

Routing rules decide what happens when a visitor requests a URL. Vercel and your framework can redirect to a new URL, rewrite a request internally, or attach response headers. This chapter explains the difference and shows how to test rules without creating loops or exposing data.

## Redirect versus rewrite

A **redirect** tells the browser to request a different URL. The address bar changes. Use it when a page has moved, a URL should be canonicalized, or an old link should lead visitors to a new location.

A **rewrite** sends the request to a different internal path or external origin while keeping the original URL in the browser. It is useful for mapping a public path to another page or proxying an API route. The browser does not see the destination path in the address bar.

A **header rule** adds or changes HTTP response headers for matching requests. Headers can control caching, content handling, security behavior, and cross-origin access. A wrong header can break a site or weaken security, so add only the values you understand.

## Use the framework's routing when possible

Frameworks such as Next.js have their own routing and configuration features. Use the framework-native method when it provides the behavior you need; for example, Vercel's CDN docs recommend `next.config.js` for Next.js caching configuration in relevant cases. Use `vercel.json`, `vercel.toml`, or `vercel.ts` for supported platform-level rules that belong at the deployment edge. Keep only one Vercel project configuration file.

## A simple redirect

A static config can redirect an old path to a new path:

```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "redirects": [
    {
      "source": "/old-docs",
      "destination": "/docs/start",
      "permanent": false
    }
  ]
}
```

A temporary redirect is useful while a move is being tested or may be reversed. A permanent redirect tells clients and crawlers that the move should persist. Confirm supported status behavior in the current docs; do not select permanence just for performance.

## A rewrite to an API service

A rewrite can route a public path to an external API:

```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "rewrites": [
    {
      "source": "/api/:path*",
      "destination": "https://api.example.com/:path*"
    }
  ]
}
```

This is a teaching example. Confirm wildcard syntax and upstream behavior for the project. An external rewrite does not automatically make the upstream secure or correct. Check the origin's authentication, CORS behavior, request methods, error handling, and caching. Do not proxy private APIs without a deliberate authorization design.

Vercel docs note that external rewrite caching is not enabled by default in the described configuration. If you enable it, make sure the upstream response is safe to cache and that user-specific data is not shared between visitors. Cache behavior belongs to Chapter 024.

## Response headers

A configuration can set headers for selected paths. For example, a security header for all routes might look like:

```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "headers": [
    {
      "source": "/(.*)",
      "headers": [
        { "key": "X-Content-Type-Options", "value": "nosniff" }
      ]
    }
  ]
}
```

This is only one header example, not a complete security policy. Headers such as Content-Security-Policy, Strict-Transport-Security, or CORS headers need values matched to your app. A permissive CORS wildcard can expose responses to origins you did not intend. Test required browser behavior and read the security chapter before applying a broad policy.

## Rule ordering and matching

High-level `redirects`, `rewrites`, and `headers` have documented processing behavior. If you use lower-level `routes`, order matters and broad catch-all patterns should usually come last. For common cases, the higher-level properties are easier to understand and maintain. Avoid combining routing properties in unsupported ways; Vercel documents errors for some mixed configurations.

When a rule does not work, check:

1. Is the configuration file at the correct project root?
2. Does the source pattern match the actual path, including capitalization and trailing slash behavior?
3. Is another framework rule or platform rule handling the request first?
4. Does the destination exist or respond correctly?
5. Is there a loop, missing capture, or unexpected query string?
6. Did the new deployment include the updated config?

## Avoid redirect loops

A redirect loop happens when URL A redirects to URL B and B redirects back to A. Browsers stop after several hops and show an error. To prevent this:

- Write down the source and destination for every rule.
- Check whether the destination itself matches the redirect source.
- Test both the old and new path.
- Check HTTP/HTTPS and apex/`www` redirects together.
- Use temporary behavior first if the canonical choice is still being evaluated.

## Example: move old blog paths

Suppose posts moved from `/posts/:slug` to `/blog/:slug`. A redirect should send the browser to the new URL while preserving the slug. Use the currently supported parameter syntax for the selected configuration format, then test several real paths including punctuation and nested names. Confirm query parameters and trailing slashes behave as intended.

## Example: single-page app fallback

A client-routed single-page app may need a fallback rewrite so direct navigation to `/settings` serves the app entry document. However, many frameworks handle this automatically. Adding a broad fallback to a framework project can hide real 404s or interfere with API routes. Use the framework's Vercel guide first and make sure API/static paths are excluded if a fallback is truly required.

## Common mistakes

- **Using redirect when the URL should remain stable:** Use a rewrite for internal routing when appropriate.
- **Using rewrite when users should see the new URL:** Use a redirect for a visible move.
- **Catch-all shadows API/static routes:** Keep broad rules last or narrow their match.
- **Overly permissive CORS:** Allow only intended origins and methods.
- **Caching personalized responses:** Ensure cache rules cannot serve one user's data to another.
- **Testing only the homepage:** Request every changed source path and important destination.
- **Duplicating framework routing:** Prefer the framework's documented native behavior when it already solves the problem.

## Exercises (with answers)

### Exercise 1: Address bar changes

A visitor requests `/guide-old` and should end up at `/guide`. Which rule type is appropriate if the address bar should change?

**Answer:** A redirect.

### Exercise 2: Proxy without URL change

You want `/api/catalog` to reach a backend while the browser keeps `/api/catalog` in its address bar. Which rule type is appropriate?

**Answer:** A rewrite, assuming the external proxy is permitted and secured correctly.

### Exercise 3: Redirect loop

Rule A sends `/old` to `/new`; another rule sends every path to `/old`. What is likely to happen?

**Answer:** Requests may loop between the rules until the browser gives up. Narrow or remove the conflicting rule and test both paths.

### Exercise 4: CORS wildcard

Why should you avoid adding a broad `Access-Control-Allow-Origin: *` rule without checking the API's data and authentication model?

**Answer:** It may allow unintended browser origins to read responses. CORS should match the API's intended callers and security design.

## Challenge: route a legacy page and API

A site is moving `/company` to `/about`, and `/api/*` should be proxied to a backend while preserving the browser URL. Describe the routing plan and tests.

**One possible answer:** Add a redirect from `/company` to `/about`, and an external rewrite from `/api/:path*` to the matching backend path using supported syntax. Keep the rules narrow, verify no catch-all shadows them, and check the upstream authentication, methods, and caching behavior. Deploy a preview; request both URLs, inspect redirect status and final address bar, test an API success and failure response, and confirm no private response is cached or exposed across users.

## Key takeaways

- Redirects change the browser URL; rewrites route internally while preserving it.
- Headers change response metadata and can affect security and caching.
- Prefer framework-native routing when it already provides the needed behavior.
- Keep rules narrow, avoid loops and broad catch-alls, and test each affected URL.
- External rewrites and cache rules require deliberate security and privacy checks.

## Official references

- [Redirects](https://vercel.com/docs/redirects)
- [Rewrites](https://vercel.com/docs/routing/rewrites)
- [Static Vercel configuration](https://vercel.com/docs/project-configuration/vercel-json)
- [Routing Middleware](https://vercel.com/docs/routing-middleware)
- [Vercel CDN behavior](https://vercel.com/docs/how-vercel-cdn-works)
