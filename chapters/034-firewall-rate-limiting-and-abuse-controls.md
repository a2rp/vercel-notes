# Chapter 034: Firewall, Rate Limiting, and Abuse Controls

## What you will learn

Public web applications receive automated traffic as well as human visits. Some automation is helpful, such as search crawlers; some creates excessive cost, steals resources, or attempts account abuse. This chapter explains Vercel Firewall and Web Application Firewall (WAF) controls, rate limits, challenges, bot rules, application-level defenses, and a careful way to introduce a new rule without blocking legitimate users.

## Layers of protection

No single firewall rule can secure an application. Think in layers:

1. **Platform protection** mitigates large-scale network attacks before they reach the app.
2. **WAF rules** inspect incoming request attributes and log, challenge, deny, or rate-limit matching traffic.
3. **Application controls** authenticate users, authorize access, validate input, and limit business actions.
4. **Provider controls** protect databases, payment APIs, email services, and other dependencies.
5. **Monitoring and response** detect unusual patterns and give the team a recovery path.

A request that passes a WAF still needs application authorization. A rate limit can slow a password-guessing source, but it does not replace strong authentication or account-level abuse controls. Conversely, application rate limits alone may still allow a flood to consume edge or function resources before the handler runs.

## Vercel Firewall and WAF overview

Vercel Firewall includes platform DDoS mitigation, IP blocking, custom WAF rules, managed rule sets, and traffic monitoring. Custom rules can match request properties such as IP, path, headers, geography, or other supported parameters. Actions include logging, challenging, denying, bypassing, redirecting, or rate limiting followed by an action. Available features, limits, and pricing vary and can change, so check current documentation and the project's plan before relying on a specific control.

Rules can take effect at the edge without rebuilding the application. That makes them useful for quick mitigation, but also means a mistaken rule can affect production immediately. Use the dashboard's review/publish workflow, audit history, and rollback options deliberately.

## Start with a log-only rule

When you observe suspicious requests to `/api/login`, do not immediately block every request matching that path. Start with a rule that logs likely abuse, observe real traffic, inspect false positives, and refine the condition. Then move to challenge or deny only after the rule behaves as expected.

Vercel recommends testing a custom rule with a log action and observing live traffic before changing its action. This helps reveal whether a mobile carrier NAT, shared office network, search crawler, or legitimate integration would be affected. Keep a record of the rule's purpose, owner, rollout date, expected effect, and rollback plan.

Rule ordering matters. If multiple rules match, their order and action behavior affect the result. Keep bypass exceptions narrowly scoped and place them intentionally. A bypass for a trusted service should identify that service using a verifiable condition; do not trust a user-controlled header such as `X-Trusted: true`.

## Rate limiting: choose the correct key

Rate limiting groups requests by a counting key and counts them over a time window. A rule may limit requests by source IP or another supported key. Rate limits can protect login, password reset, search, expensive generation, or an endpoint that calls a paid third-party API.

Choose the key according to the abuse pattern:

- **IP address:** Useful for simple floods, but many users can share one NAT or carrier IP, and attackers can rotate addresses.
- **Authenticated user ID:** Useful for per-account quotas; implement it in application logic or a supported key configuration when available.
- **API key or tenant:** Useful for service clients and multi-tenant workloads, but do not use untrusted values without validating them.
- **Endpoint-specific combination:** A login rule may need IP plus account identifier, while a public search endpoint may use IP or a bot signal.

Vercel WAF rate-limiting features and available counting keys depend on plan. Current documentation lists specific algorithms, minimum/maximum windows, and rule counts; review them rather than copying a threshold from an old example. A fixed-window limit can reset at a boundary, so bursts around two adjacent windows may exceed a simple “requests per minute” intuition.

Rate limits should protect the resource without turning normal use into an outage. For example, a search endpoint may allow more requests than a password-reset endpoint. Return a clear `429 Too Many Requests` where the configured action supports it, and make the client back off instead of retrying rapidly.

## Combine edge and application limits

Edge rate limits can reject traffic before the function runs. Application-level limits can apply richer rules, such as “five password resets per verified account per hour” or “100 reports per paid tenant per day.” For critical workflows, combine layers:

- Edge rule to reduce bursts from an abusive source.
- Application limiter keyed by user/account to enforce product policy.
- Provider-level quota and spending alert to cap external costs.
- Monitoring to detect blocked legitimate users or changing attack patterns.

Do not trust `X-Forwarded-For` blindly in application code. Use the platform's supported client IP mechanism and verify how proxies set headers. A spoofable IP-derived policy can be bypassed or can penalize the wrong user.

## Bot controls and legitimate automation

Bot protection can challenge traffic that does not behave like a normal browser, while allowing verified crawlers according to the managed ruleset. Challenges can reduce automated abuse but may interfere with APIs, accessibility tools, command-line clients, or browser automation. Test with the clients your application actually supports.

For known services such as a payment webhook or uptime monitor, create a narrow exception based on robust provider verification, such as a documented signature check or stable network property where appropriate. A request should still verify the provider's cryptographic signature in application code. Do not bypass security solely because the `User-Agent` says “Stripe” or “Googlebot”; clients can forge text headers.

If a reverse proxy or another CDN sits in front of Vercel, review Vercel's bot protection documentation. A proxy may obscure the original signals used for bot detection, changing accuracy and challenge behavior.

## A safe rollout and rollback process

1. Define the behavior to protect and the abuse you have observed.
2. Choose a matching condition and rate-limit key that does not depend on a spoofable value.
3. Start in log mode and inspect live requests, including known integrations and accessibility needs.
4. Adjust the scope and threshold based on evidence.
5. Enable challenge or rate-limit action; use deny only when a hard block is justified.
6. Monitor allowed, challenged, denied, and rate-limited counts and watch for customer impact.
7. Keep a rollback path and owner available, because firewall configuration can affect production immediately.

For incident response, a temporary narrow rule may be safer than a broad permanent block. Record why it exists and when it should be reviewed or removed.

## Common mistakes

- **Blocking on the first suspicious pattern:** Observe with logging first and check false positives.
- **Using only IP address for account abuse:** NATs and rotating networks make IP a partial signal; add account-aware controls.
- **Trusting a User-Agent or custom header:** These are often forgeable. Verify a signed request or trusted platform signal.
- **Applying one threshold to every endpoint:** Login, search, webhook, and static-page traffic have different expected patterns.
- **Breaking webhooks with a challenge:** Keep trusted machine-to-machine routes compatible and verify signatures in the app.
- **Assuming WAF success means secure access:** Continue authentication, authorization, validation, and resource quotas in the handler.
- **Forgetting rule cost/plan limits:** Check current WAF rate limits, metering, and team plan details.

## Exercises (with answers)

1. **A login endpoint receives automated password guesses. Why start with log mode before denial?**
   **Answer:** It reveals real traffic and false positives, such as users behind shared IPs, before a production rule blocks legitimate sign-ins.

2. **One office's users share an IP address and exceed a low IP limit. What does this tell you?**
   **Answer:** IP-only limits may group unrelated people. Adjust the threshold or add account-aware limits and other signals.

3. **A webhook sends a `User-Agent: TrustedProvider` header. Is that enough to bypass a challenge?**
   **Answer:** No. User-Agent can be forged. Use a narrow rule and verify the provider's cryptographic signature in the application.

4. **A bot floods a costly text-generation endpoint. What layers could reduce damage?**
   **Answer:** Edge rate limiting/challenge, authenticated per-user or per-tenant quotas, provider budgets, request validation, concurrency controls, and monitoring.

5. **What should happen when a legitimate client hits a rate limit?**
   **Answer:** Return or surface a clear rate-limited response, such as 429 where supported, and tell the client to back off rather than retry immediately.

## Challenge: protect an expensive report endpoint

An authenticated dashboard exposes `/api/reports/generate`, which can cost money to run. Create a layered protection plan that limits abuse without blocking a team's normal weekly use. Include rollout and monitoring steps.

### One possible solution

1. Require authentication and authorize the user for the requested tenant before starting work.
2. Validate report parameters and deduplicate identical active jobs so repeated clicks do not trigger repeated generation.
3. Add an application quota keyed by tenant/user with a documented weekly allowance and an override for administrators.
4. Add a WAF rate-limit rule to dampen extreme bursts at the edge. Begin with Log, inspect real traffic, then publish a reasonable rate-limit action.
5. Return `202` with a job ID and process expensive work asynchronously with appropriate queue/workflow handling.
6. Add provider spending alerts and log safe fields: request ID, tenant ID if permitted, job ID, outcome, and duration—not report content or secrets.
7. Monitor 429s, blocked/challenged traffic, job queue age, report failures, and cost. Provide a rollback path if the rule harms legitimate users.

## Key takeaways

- WAF rules reduce harmful traffic before it reaches application code, while handlers still enforce user authorization and business quotas.
- Start new rules in log mode, inspect traffic, then challenge or deny with a scoped condition.
- Choose rate-limit keys and thresholds based on actual users and resource cost.
- Verify machine-to-machine requests cryptographically; do not trust forgeable headers.
- Monitor rule effectiveness and customer impact, and keep a production rollback plan.

## Official references

- [Vercel: Firewall overview](https://vercel.com/docs/vercel-firewall)
- [Vercel: WAF](https://vercel.com/docs/vercel-firewall/vercel-waf)
- [Vercel: WAF custom rules](https://vercel.com/docs/vercel-firewall/vercel-waf/custom-rules)
- [Vercel: WAF rate limiting](https://vercel.com/docs/vercel-firewall/vercel-waf/rate-limiting)
- [Vercel: Bot Management](https://vercel.com/docs/bot-management)
- [Vercel: WAF IP blocking](https://vercel.com/docs/vercel-firewall/vercel-waf/ip-blocking)
- [Vercel: WAF usage and pricing](https://vercel.com/docs/vercel-firewall/vercel-waf/usage-and-pricing)
