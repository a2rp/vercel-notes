# Chapter 023: Edge Runtime and Request Interception

## What you will learn

The Edge Runtime is a lightweight server environment built around web-standard APIs. Routing Middleware runs before a request reaches the main application and can inspect or adjust that request. This chapter explains how these tools differ from Node.js functions and how to use interception safely.

## What is the Edge Runtime?

The Edge Runtime provides APIs such as `fetch`, `Request`, and `Response` in an isolated JavaScript environment. It is designed for code that needs to inspect a request and respond or route it quickly. It is not a full Node.js environment: filesystem access, `require`, native modules, and libraries that depend on unsupported Node APIs may not work.

A small handler might inspect a request and return a response:

```ts
export function GET(request: Request) {
  const url = new URL(request.url);
  return Response.json({ path: url.pathname });
}
```

This code uses web-standard objects and does not need Node-specific APIs. The exact route file placement and runtime selection depend on the framework.

## What is Routing Middleware?

Routing Middleware executes before the request is fully processed by the site. It can inspect headers, cookies, paths, or query parameters and then continue, rewrite, redirect, add headers, or return a response early. On Vercel, current docs describe Routing Middleware as running before the cache, which can help personalize otherwise static content.

Use it for small routing decisions such as:

- redirecting a visitor based on locale;
- rewriting a short public path to another route;
- setting request/response headers;
- applying a lightweight access or feature check before rendering;
- routing users to a suitable version of a page.

Do not put large database workflows or expensive application logic in request interception. Every request that matches the middleware can execute it, so keep the logic fast and limit unnecessary network calls.

## Framework names and runtime changes

Framework conventions change. For example, current Vercel documentation says Next.js 16 renamed the middleware file to `proxy.ts` and the exported function to `proxy`; that Next.js version uses Node.js for this Proxy feature and does not support the Edge Runtime there. Earlier Next.js versions and other frameworks may still use `middleware.ts` with different runtime options.

Always check the framework guide for the installed version. A file that compiles under one framework release may not be discovered or may have a different runtime in another release. Do not copy a `middleware.ts` example into a newer Next.js project without verifying the current convention.

## Edge versus Node.js

Choose the Edge Runtime when the handler uses compatible web APIs and a lightweight, request-time decision benefits from edge execution. Choose Node.js when the code needs Node APIs, packages with Node dependencies, native modules, or a framework feature that expects Node.

A useful comparison:

| Question | Edge may fit | Node.js may fit |
|---|---|---|
| Uses `fetch`, `Request`, `Response`? | Yes | Yes |
| Needs filesystem or `require`? | No | Usually better |
| Depends on native Node package? | Usually no | Often yes |
| Does simple routing before app response? | Often | Also possible depending on framework |
| Must use a Next.js 16 `proxy.ts`? | No, current docs say Node.js | Yes |

Check library compatibility, not only the top-level package name. A dependency may import another package that expects Node-specific APIs.

## Keep authorization in the right place

Routing Middleware can be a helpful early check, but sensitive data access must still be authorized at the function, route handler, or data-access layer that reads or changes the data. Requests can reach APIs through paths that differ from the page UI. Do not depend on a redirect in middleware as the only security control for an API or database operation.

For example, middleware may redirect unauthenticated visitors from `/dashboard` to `/login`, while the `/api/account` handler still validates the user's session and checks that the user owns the requested account. This layered approach avoids exposing data if a route is called directly.

## Performance and limits

Middleware runs on matching requests, so unnecessary work adds latency across traffic. Prefer local header/cookie checks over a remote API call when appropriate, but do not trade away security for speed. If a remote check is required, handle timeouts and failures deliberately.

Edge functions have runtime-specific API and duration constraints. Request interception also has request/URL/header limits. These can change, so consult the current Edge and Middleware documentation before handling large payloads or long-running streams. Do not read and buffer a large request body merely to make a routing decision.

## Example: locale routing

A lightweight middleware can inspect an `Accept-Language` header and route a visitor to a localized path if no locale is already present. It should avoid redirecting `/fr/about` back to `/fr/about`, preserve query parameters when intended, and use a stable fallback language. Test supported languages, unknown values, and paths that should not be localized.

## Common mistakes

- **Using Node-only packages in Edge:** Check transitive dependencies and runtime compatibility.
- **Running database workflows in middleware:** Move application data operations to the appropriate route/function.
- **Treating middleware as the only authorization layer:** Recheck access at protected data operations.
- **Creating redirect loops:** Ensure a destination does not match the same redirect condition.
- **Copying outdated framework file names:** Check the installed framework version; Next.js 16 uses `proxy.ts` according to current Vercel docs.
- **Assuming the Edge Runtime means every request is faster:** Network calls and data locality still determine latency.

## Exercises (with answers)

### Exercise 1: Runtime compatibility

A package reads files using Node's `fs` module. Is it a safe assumption that it runs in the Edge Runtime?

**Answer:** No. The Edge Runtime does not provide general filesystem access. Use a compatible approach or a Node.js function/runtime.

### Exercise 2: Middleware responsibility

Should a middleware redirect be the only protection for an API that returns private user data?

**Answer:** No. The API handler must authenticate and authorize the user before returning the data.

### Exercise 3: File convention

You are starting a Next.js 16 project and find an old `middleware.ts` example. What should you verify?

**Answer:** Check the current Next.js and Vercel docs. Current Vercel guidance says Next.js 16 uses `proxy.ts` with a `proxy` export and Node.js runtime for that feature.

### Exercise 4: Keep middleware quick

Why should middleware avoid calling several remote services on every page request?

**Answer:** It adds latency and creates more failure points on a path that may run for many requests. Keep interception lightweight and move complex work into an application route or background process.

## Challenge: protect a dashboard route

A site has `/dashboard` and `/api/private-data`. Describe what middleware may do and what the API must still do.

**One possible answer:** Middleware can redirect an unauthenticated browser request from `/dashboard` to `/login` as a user-experience improvement. The API must independently validate the session, check authorization for the requested data, and return only permitted fields. Test direct calls to `/api/private-data` while signed out and while signed in as a user without access.

## Key takeaways

- Edge provides a constrained, web-standard JavaScript runtime; it is not full Node.js.
- Routing Middleware runs early and is best suited to lightweight request decisions.
- Framework file conventions and runtime support vary by version.
- Apply authorization at the protected data operation, not only in middleware.
- Verify current runtime, API, request-size, and duration limits before deployment.

## Official references

- [Edge Runtime](https://vercel.com/docs/functions/runtimes/edge)
- [Routing Middleware](https://vercel.com/docs/routing-middleware)
- [Vercel Functions runtimes](https://vercel.com/docs/functions/runtimes)
- [Vercel CDN request flow](https://vercel.com/docs/how-vercel-cdn-works)
- [Next.js middleware/proxy conventions](https://nextjs.org/docs/app/api-reference/file-conventions/proxy)
