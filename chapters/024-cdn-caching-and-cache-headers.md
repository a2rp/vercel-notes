# Chapter 024: CDN Caching and Cache Headers

## What you will learn

A content delivery network (CDN) caches responses near visitors so the application does not need to recreate the same response on every request. This chapter explains cache freshness, `Cache-Control` directives, Vercel-specific CDN headers, cache keys, and the privacy risks of caching personalized responses.

## Why cache a response?

If a public page returns the same content to many people, caching can reduce repeated work and improve response time. A cache stores a response for a period of time. The difficult question is not “Can this be cached?” but “Who may safely receive this response, and how stale may it be?”

Good cache candidates include a public product description, a marketing page, or a static asset with a content-hashed URL. A private account response that differs for each user should not be shared through a public CDN cache.

Vercel's CDN is framework-aware. Supported frameworks can generate caching behavior automatically. Prefer framework caching features when they provide the intended behavior; manually setting headers can interact with or override framework-managed caching.

## Cache-Control basics

A response may include a `Cache-Control` header. Common directives include:

- `public`: shared caches may store the response.
- `private`: the response is intended for an individual browser, not shared caches.
- `no-store`: do not store the response.
- `max-age=60`: a browser cache may treat the response as fresh for 60 seconds.
- `s-maxage=300`: a shared CDN cache may treat it as fresh for 300 seconds.
- `stale-while-revalidate=60`: a cache may serve a stale response for a short window while refreshing it in the background.

The right policy depends on the data. A public page that can be five minutes old can have a longer shared-cache lifetime than a live inventory count. For frequently changing values, use a short TTL or a framework revalidation/invalidation mechanism.

## Vercel's targeted cache headers

Vercel supports several cache-control headers with a priority order:

1. `Vercel-CDN-Cache-Control` controls Vercel's cache and is not forwarded to the browser.
2. `CDN-Cache-Control` can control Vercel and other CDN caches separately from the browser.
3. `Cache-Control` is a web-standard header used as the fallback and is visible to clients.

If only `Cache-Control` is set, Vercel may consume `s-maxage` for its CDN and strip that directive before returning the header to the browser. If multiple cache headers are set, the Vercel-specific header has higher priority for Vercel's cache. Check the current official documentation before combining these headers.

Example for a public response with a short browser cache and longer shared-cache lifetime:

```http
Cache-Control: public, max-age=60, s-maxage=300, stale-while-revalidate=60
```

This is an example, not a universal recommendation. Never apply it to user-specific data without a correct cache-key and authorization design.

## Cache keys and `Vary`

A cache key identifies which requests can share a cached response. The URL is a major part of the key. The `Vary` header can tell caches that certain request headers affect the response. For example, if a response changes based on a language header, the cache may need to vary by that header.

Do not add `Vary: Cookie` or broad vary rules without understanding the cache consequences. They can reduce cache reuse or create unexpected behavior. More importantly, do not assume a header alone makes a response safe to cache. A personalized response must be isolated correctly and should not be publicly cached by accident.

For content that changes according to a logged-in user, a safe starting point is to avoid shared caching unless the framework or platform documents a secure personalized caching approach. Test as two different users and confirm one never sees the other's response.

## Inspect cache behavior

After a preview deployment, inspect response headers using browser developer tools or a command-line request. Vercel exposes an `x-vercel-cache` response header for cache state in applicable cases. Values can indicate whether the response was served from cache, missed, or revalidated; exact values and behavior can vary.

A practical test:

1. Request the same URL more than once.
2. Record `Cache-Control`, targeted CDN headers that reach the client, and `x-vercel-cache`.
3. Change the source data or deploy an update.
4. Confirm the response becomes fresh within the expected window.
5. Test with different users, query parameters, and relevant headers.

Do not rely only on a browser refresh: browser developer tools may send `Pragma: no-cache`, which can cause synchronous revalidation and change observed behavior.

## Cache invalidation and freshness

A cached response may remain available until it expires or is invalidated. A short TTL improves freshness but increases origin/function traffic. A long TTL reduces repeated work but may serve stale content longer. Framework systems such as ISR or data caches may provide on-demand invalidation, tags, or background regeneration; those are covered in Chapter 025.

When using a content hash in a static asset URL, a changed file gets a different URL, so a long cache lifetime can be safe. A stable URL such as `/config.json` needs a freshness plan if its contents change.

## Common mistakes

- **Caching a private response publicly:** This can expose one user's data to another.
- **Assuming `max-age` controls every cache identically:** Shared CDN and browser lifetimes may differ.
- **Using long TTL for frequently changing values:** Visitors may see stale data longer than intended.
- **Manually overriding framework caching:** The framework's cache model may be bypassed or made inconsistent.
- **Ignoring cache keys:** Query parameters, cookies, or headers may change the response.
- **Testing only one user:** Cross-user tests reveal cache leaks.
- **Assuming a redeploy instantly purges every cache type:** Framework caches and CDN caches may have different invalidation behavior.

## Exercises (with answers)

### Exercise 1: Shared or private?

A response contains a user's account balance. Should it use a public shared cache by default?

**Answer:** No. It is user-specific and sensitive. Use a private/no-store policy unless you have a documented, correctly isolated caching design.

### Exercise 2: Browser versus CDN

What does `s-maxage` generally control compared with `max-age`?

**Answer:** `s-maxage` is intended for shared caches such as a CDN, while `max-age` also controls freshness for browser caches. Verify how Vercel forwards and consumes the directives.

### Exercise 3: Content-hashed asset

Why can an asset with a new content hash often use a long cache lifetime?

**Answer:** A content change produces a different URL, so clients requesting the old URL cannot confuse it with the new content. This depends on the build tool and URL generation.

### Exercise 4: Two users see same page

A page differs by signed-in user but is served with `public, s-maxage=600`. What should you investigate immediately?

**Answer:** Whether the shared cache is leaking personalized content. Disable shared caching or implement a documented cache key/isolation approach, then test with different accounts.

## Challenge: cache a public catalog safely

A public catalog page changes a few times per hour. Propose a cache strategy and validation plan.

**One possible answer:** Use a short shared-cache lifetime that matches the product's freshness tolerance, with background revalidation if supported. Keep browser caching shorter if users should see updates quickly. Avoid including user-specific prices or private account data in the shared response. Test repeated requests, a source update, stale/revalidated behavior, and response headers in Preview. Confirm that framework caching and manual headers do not conflict.

## Key takeaways

- CDN caching reduces repeated work, but cache scope and freshness must match the data.
- Vercel supports browser and CDN-specific cache-control headers with documented priority.
- Never publicly cache personalized or sensitive data without deliberate isolation.
- Inspect response headers and test multiple requests/users rather than guessing.
- Prefer framework-aware caching when it fits; study invalidation before tuning manual headers.

## Official references

- [Vercel CDN cache](https://vercel.com/docs/caching/cdn-cache)
- [Cache-Control headers on Vercel](https://vercel.com/docs/caching/cache-control-headers)
- [Response headers](https://vercel.com/docs/headers/response-headers)
- [How the Vercel CDN works](https://vercel.com/docs/how-vercel-cdn-works)
- [Incremental Static Regeneration](https://vercel.com/docs/incremental-static-regeneration)
