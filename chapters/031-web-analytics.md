# Chapter 031: Web Analytics

## What you will learn

Web analytics helps answer questions about how people use a website: which pages are visited, where visitors come from, and whether a key action such as a signup succeeds. This chapter introduces Vercel Web Analytics, sets it up in a framework app, adds a carefully chosen custom event, explains dashboard dimensions and privacy, and distinguishes analytics from performance monitoring.

## Start with a question

Analytics is most useful when it answers a specific product question. Examples:

- Are visitors finding the pricing page?
- Which public article brings readers to the site?
- How often is the signup form submitted successfully?
- Did a redesign increase completed purchases?

Collect only the data needed to answer the question. A collection of events without a decision or question behind them quickly becomes noisy. Define the event name, when it fires, and what properties it needs before writing tracking code.

## What Vercel Web Analytics provides

Vercel Web Analytics can automatically record page views and show aggregated information such as pages, routes, hostnames, referrers, geography, device type, operating system, and browser. Data is available in the Vercel project dashboard, and panels can be filtered and exported. This is product/site usage analytics; it does not replace error logs or Core Web Vitals monitoring.

Vercel documents its analytics as privacy-focused and without third-party cookies, using an anonymous visitor identifier derived from the request and discarding the session after a limited period. This does not mean a site owner can ignore privacy obligations. URLs, query strings, event properties, or referrers can contain personal data. Review your application routes and analytics settings, and follow privacy rules that apply to your audience and business.

## Enable it and add the package

Enable Web Analytics for the Vercel project in the dashboard, then install the package:

```bash
pnpm add @vercel/analytics
```

For a Next.js App Router application, place the component in the root layout so it is present across pages:

```tsx
// app/layout.tsx
import { Analytics } from "@vercel/analytics/next";

export default function RootLayout({
  children,
}: Readonly<{ children: React.ReactNode }>) {
  return (
    <html lang="en">
      <body>
        {children}
        <Analytics />
      </body>
    </html>
  );
}
```

The import path depends on the framework. Vercel's quickstart has separate examples for Next.js, SvelteKit, Nuxt, and other supported setups. After deployment and visits, check the dashboard and the browser's Network panel to confirm the analytics request is being sent. Local development may not behave exactly like a deployed project, so verify with a Preview deployment as well.

## Track an action with a custom event

Page views answer “which pages were visited?” A custom event can answer “did someone complete a meaningful action?” In a client component, use a short event name and only non-sensitive properties:

```tsx
"use client";

import { track } from "@vercel/analytics";

export function PricingButton() {
  return (
    <button
      onClick={() => {
        track("pricing_cta_clicked", { placement: "hero" });
        window.location.href = "/signup";
      }}
    >
      Start a trial
    </button>
  );
}
```

Track completed outcomes where possible. A click is not the same as a successful signup; the user may close the page before the request succeeds. For a purchase or successful account creation, a server-side event may provide a more reliable signal:

```ts
// In a server action or route handler after a confirmed signup:
import { track } from "@vercel/analytics/server";

await track("signup_completed", { method: "email" });
```

Use server-side tracking only after the underlying operation succeeds. Avoid sending email addresses, names, access tokens, full URLs with user IDs, or payment details as event properties. The current custom-events documentation describes plan availability and property limits; verify them in the current plan and pricing documentation.

Choose consistent event names such as `signup_completed`, `checkout_started`, and `purchase_completed`. Avoid names that include a user ID, random value, or timestamp, because each unique name makes reports difficult to interpret. Property values should be small, useful categories, such as `{ method: "email" }`, not raw user input.

## Keep URLs and event properties free of personal data

Page paths can reveal sensitive information if the application puts a person's name, email, invoice number, or secret token in the URL. Query strings can contain search terms, referral codes, or reset tokens. Do not put secrets or personal identifiers in URLs in the first place. Use route parameters that describe resource types rather than people, and redact sensitive values before sending analytics where supported.

Review the `beforeSend` configuration for your package version if you need to modify or drop page-view data. Configure redaction before launch, then test routes with realistic but synthetic values. For custom events, keep the payload minimal and avoid user-level identification unless you have a clearly justified, compliant design.

## Use the dashboard

After traffic arrives, open the project's Analytics page and select an appropriate time range and environment. Useful dimensions include:

- **Pages:** the visited URL, generally without query parameters.
- **Route:** the framework route pattern, such as `/blog/[slug]`.
- **Referrers:** sites or pages that sent visitors, subject to browser policy and link settings.
- **Hostname:** useful when a project serves multiple domains or tenants.
- **Custom events:** counts and property breakdowns for the event names you defined.

Filter one panel at a time to answer the question you started with. Export data only when needed and store exports responsibly. Analytics counts can be affected by browser behavior, ad blockers, network errors, or deployment configuration; treat them as a useful measurement, not a perfect census of every person.

## Analytics versus Speed Insights and observability

Web Analytics focuses on product usage and audience trends. Speed Insights focuses on real-user performance measurements such as Core Web Vitals. Runtime logs and observability help investigate a function error or slow request. These tools complement one another:

- If signups fell, analytics can show where the funnel changed.
- If the signup page became slow, Speed Insights can show user-experienced performance changes.
- If the signup API returns errors, runtime logs can help identify the failing function.

Do not use a page-view dashboard as an error-monitoring system. Do not treat a custom `button_clicked` event as proof that a backend operation completed.

## Events, plans, and cost awareness

An event can mean an automatically recorded page view or a custom event. Plan entitlements, included event counts, reporting retention, and billing can change. Before enabling analytics on a high-traffic project, review the current limits and pricing. Events may count across multiple projects within a team, depending on the plan. Use the dashboard's usage information rather than relying on an old tutorial's numbers.

Track events at meaningful boundaries instead of instrumenting every hover or repeated render. A component that fires tracking code during rendering can send duplicate events. Put the call inside the user action or after a confirmed server operation. If a client-side route transition triggers a custom event, test it in a production-like build to ensure it fires once.

## Common mistakes

- **Tracking everything:** Start with a small event plan tied to product questions.
- **Sending personal data:** Never add email addresses, access tokens, names, or private IDs to custom event properties.
- **Treating a click as success:** Track a server-confirmed completion when measuring completed outcomes.
- **Firing events during render:** Track from an action or confirmed operation, not from component rendering.
- **Assuming privacy features remove all obligations:** Review URLs, event data, privacy notices, and applicable requirements.
- **Expecting instant dashboard data:** Deploy, collect traffic, and allow the dashboard to process and display data.
- **Confusing usage analytics and performance metrics:** Use Web Analytics for behavior and Speed Insights for real-user performance.

## Exercises (with answers)

1. **You want to know how many visitors complete signup. Is a `signup_button_clicked` event sufficient?**
   **Answer:** No. The click does not prove the signup succeeded. Track a server-side `signup_completed` event only after the account creation succeeds.

2. **Should an event include the user's email so the team can contact people who clicked?**
   **Answer:** No. Avoid personally identifying information in analytics properties. Contact workflows should use the authenticated product database and its consent/access rules, not an analytics event payload.

3. **A dynamic route is `/invoice/123456`. What privacy question should you ask?**
   **Answer:** Could the path or identifier reveal a person's financial activity or allow identification? Prefer a generic route dimension or redact the sensitive path value before sending analytics.

4. **Which tool is best for investigating whether a page's Largest Contentful Paint worsened?**
   **Answer:** Speed Insights or another real-user performance tool; Web Analytics is for usage patterns.

5. **A custom event fires twice after a page transition. Where should you look?**
   **Answer:** Check whether tracking is called during render or from multiple effects/handlers, whether the analytics component is mounted more than once, and whether client-side route logic duplicates the event.

## Challenge: measure a signup funnel responsibly

Instrument a simple funnel with three events: a visitor starts signup, the server confirms account creation, and the user verifies their email. Define names and safe properties, then explain how you would compare funnel steps without sending personal information.

### One possible solution

1. Track `signup_started` from the signup page's intentional start action with a property such as `{ method: "email" }`.
2. Track `signup_completed` server-side only after the account record is committed, with the same non-sensitive method property.
3. Track `email_verified` server-side only after the verification token is validated. Do not include the token, email address, or user ID.
4. Compare aggregate event counts by time range, deployment environment, and safe method category. Use consistent event names and verify each fires once.
5. Review route/query redaction and privacy requirements before enabling collection. Use synthetic test data in Preview, then monitor production events and the current usage dashboard.

## Key takeaways

- Enable Analytics in the project, add the framework package, and verify a deployed request.
- Use a small event plan with stable names and minimal non-sensitive properties.
- Track successful outcomes after the server confirms them; a click is only an intent.
- Review URLs and custom data for personal information, even with privacy-focused analytics.
- Use Web Analytics for visitor behavior, Speed Insights for performance, and logs for runtime failures.

## Official references

- [Vercel: Web Analytics](https://vercel.com/docs/analytics)
- [Vercel: Web Analytics quickstart](https://vercel.com/docs/analytics/quickstart)
- [Vercel: Custom events](https://vercel.com/docs/analytics/custom-events)
- [Vercel: Analytics privacy and compliance](https://vercel.com/docs/analytics/privacy-policy)
- [Vercel: Using Web Analytics](https://vercel.com/docs/analytics/using-web-analytics)
- [Vercel: Analytics pricing and limits](https://vercel.com/docs/analytics/limits-and-pricing)
- [Vercel: Speed Insights](https://vercel.com/docs/speed-insights)
