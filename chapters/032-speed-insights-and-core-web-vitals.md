# Chapter 032: Speed Insights and Core Web Vitals

## What you will learn

Speed Insights reports how real visitors experience a deployed website. This chapter introduces the Core Web Vitals, sets up Vercel Speed Insights, explains the difference between field and lab measurements, and gives a practical method for finding and fixing performance problems. The goal is not to chase a perfect score; it is to make the site feel fast, responsive, and stable for real users.

## What Core Web Vitals measure

The current Core Web Vitals focus on three parts of the user experience:

| Metric | What it tells you | Good target |
|---|---|---:|
| LCP (Largest Contentful Paint) | When the main visible content finishes appearing | 2.5 seconds or less |
| INP (Interaction to Next Paint) | How quickly the page responds after a user interaction | 200 milliseconds or less |
| CLS (Cumulative Layout Shift) | How much visible content moves unexpectedly | 0.1 or less |

These recommendations are evaluated at the 75th percentile, often segmented by device type. That means a good average alone can hide a slow experience for a substantial group of mobile visitors. Thresholds can evolve; confirm the latest official Web Vitals guidance when setting performance goals.

### LCP: show the main content promptly

The LCP element is often a hero image, a large heading, or a video poster. A slow LCP may come from a slow server response, a large image, a render-blocking stylesheet, late font loading, or client-side JavaScript that delays content. First identify the actual LCP element in field and browser performance tools, then work backward through its request and rendering path.

### INP: respond to interaction quickly

INP measures the delay between an interaction—such as a tap, click, or key press—and the next visible browser update. Long JavaScript tasks, expensive component rendering, large event handlers, and too much main-thread work can make an interface feel stuck. A page can load quickly and still have poor INP after a user opens a menu or filters a large list.

### CLS: keep the layout steady

CLS measures unexpected movement of visible content. Common causes include images without reserved dimensions, ads or embeds inserted without space, web fonts that change text size, and banners that appear above content after load. Reserve space before asynchronous content arrives and avoid moving the user's current reading or click target.

## Field data and lab data

**Field data** comes from real visitors using different devices, networks, browsers, and input methods. It shows what people actually experience, but requires traffic and may take time to accumulate. Vercel Speed Insights collects performance data from deployed visits and organizes it by route or page.

**Lab data** comes from a controlled test such as Lighthouse. It is repeatable and useful for diagnosing a page under a specified test environment, but it cannot represent every user's device, geography, or interaction. Use lab measurements to investigate and field measurements to assess whether real experiences improved. A good lab score does not guarantee good field results, and vice versa.

## Enable Speed Insights

Enable Speed Insights for the project in the Vercel dashboard, add the package, and place its component in the app's shared layout. For Next.js:

```bash
pnpm add @vercel/speed-insights
```

```tsx
// app/layout.tsx
import { SpeedInsights } from "@vercel/speed-insights/next";

export default function RootLayout({
  children,
}: Readonly<{ children: React.ReactNode }>) {
  return (
    <html lang="en">
      <body>
        {children}
        <SpeedInsights />
      </body>
    </html>
  );
}
```

The component and import differ by framework and Next.js version; use the quickstart for your app. Deploy the change to Vercel and visit the site. Check the browser Network panel for the Speed Insights request and the project dashboard for incoming data. If the dashboard is empty, confirm the feature is enabled, the package is included in the deployed bundle, requests are not blocked, and enough visits have occurred.

Speed Insights has usage limits and plan-specific features. The package can support a `sampleRate` setting to reduce the percentage of data points sent. Sampling can reduce usage but also reduces the number of observations; do not lower it so far that important routes or user groups disappear from the data. Check current limits and pricing in Vercel's documentation and dashboard before enabling it on a high-traffic site.

## Read the Speed Insights dashboard

Open Speed Insights from the project dashboard and select a timeframe and environment. Compare routes, devices, and metric distributions. A low score on one route may reveal a page-specific image or interaction problem. A regression across many routes may point to a shared layout, font, script, or server issue.

Use element attribution when available to find which page element is associated with LCP, CLS, or INP. Treat attribution as a debugging clue, not a complete diagnosis. For example, an LCP image may be slow because its server response is late, because it is oversized, or because the browser only discovers it after JavaScript runs. Inspect the network waterfall and page rendering to tell the difference.

## A repeatable performance improvement loop

1. **Choose a user journey.** For example, open a product page and add the item to a cart.
2. **Find the weakest real-user metric.** Compare mobile and desktop; inspect route-level results.
3. **Identify the responsible work.** Use element attribution, browser Performance tools, and request waterfalls.
4. **Make one targeted change.** Examples: resize the LCP image, split a large client component, or reserve image space.
5. **Test the same journey.** Use Lighthouse or browser tools to catch regressions before deployment.
6. **Deploy and compare field data.** Wait for enough visits, compare similar routes and device groups, and note the deployment change.
7. **Keep the improvement.** Add a regression check or performance budget where it can catch the same issue later.

Changing several things at once makes it hard to know what helped. Keep a small before/after record: route, device group, metric percentile, change, and observation period.

## Common improvement techniques

For LCP, optimize the actual main image, provide responsive sizes, use the framework image component when it suits the project, and avoid lazy-loading the visible hero image. Reduce server latency and ensure the main content does not wait for unnecessary client JavaScript.

For INP, keep event handlers short, split expensive work, avoid unnecessary rerenders, defer non-critical scripts, and use a web worker for suitable CPU-heavy tasks. Do not move all state to the server or add memoization everywhere without measuring; diagnose the interaction first.

For CLS, set image dimensions or aspect ratios, reserve space for ad/iframe/embed content, avoid inserting banners above the viewport, and use font loading strategies that reduce large text reflows. Test slow network and font-loading conditions, not just a warm desktop cache.

## Privacy and interpretation

Performance data should be used to improve the site, not to identify individual visitors. Review the package's privacy guidance and any custom data configuration. If you add custom performance reporting, avoid including names, emails, tokens, or full URLs with personal identifiers. Compare aggregate data by route and device group.

Traffic composition changes can affect metrics. A promotion that brings many first-time mobile users may shift results even when the code did not regress. Compare like with like, look at percentiles and sample counts, and avoid conclusions from a handful of visits.

## Common mistakes

- **Optimizing only a Lighthouse score:** Use lab tools for diagnosis and field data to understand real visitors.
- **Using only averages:** Review percentiles and separate mobile and desktop where possible.
- **Fixing the wrong metric:** A faster LCP does not necessarily improve interaction delay or layout stability.
- **Loading a hero lazily:** A visible LCP image may need earlier loading, not lazy loading.
- **Changing many things at once:** Make measured, targeted changes so the effect is clear.
- **Expecting data immediately:** Field metrics need real visits and processing time.
- **Ignoring usage costs or sample size:** Check current plan limits and use sampling only with a clear understanding of its effect.

## Exercises (with answers)

1. **LCP is 3.4 seconds on mobile, and the LCP element is a large hero photo. What should you inspect first?**
   **Answer:** Inspect the image source size and format, responsive `sizes`, request priority, server response, and when the browser discovers the image. Then make a targeted image/loading improvement and compare field data.

2. **A page loads quickly, but opening its filter menu feels delayed. Which metric is most relevant?**
   **Answer:** INP, because it measures how quickly the browser presents a response after interaction.

3. **A heading jumps downward after a web font loads. Which metric can this affect and how might you reduce it?**
   **Answer:** CLS. Choose compatible fallback metrics, reserve stable layout, and tune font loading so the swap does not create a large reflow.

4. **Why can Lighthouse say “fast” while real visitors still report slow pages?**
   **Answer:** Lighthouse uses a controlled lab setup. Real visitors have different networks, devices, geographies, caching states, and interactions; field data measures those experiences.

5. **Your site has only ten measured visits after a release. Should you declare a 50 ms improvement a win?**
   **Answer:** Not confidently. The sample is small and may not represent users. Continue collecting data and compare similar cohorts and percentiles.

## Challenge: improve a slow landing page

The landing page has a slow hero image, a delayed font swap, a large JavaScript menu, and no clear baseline. Create a measurement plan and propose one change for LCP, one for INP, and one for CLS. Explain how you will know whether each change helped real visitors.

### One possible solution

1. Enable Speed Insights and record mobile/desktop field data for the landing route, including current LCP, INP, and CLS distributions. Use Lighthouse and a browser performance recording as a diagnostic baseline.
2. For LCP, inspect the hero's dimensions and request waterfall; serve a responsive optimized image and prioritize it if it is the actual above-the-fold LCP element.
3. For INP, profile the menu-open interaction; reduce synchronous work and render only the active menu content where appropriate.
4. For CLS, reserve the hero's aspect ratio and choose font fallback/loading behavior that minimizes reflow.
5. Make and deploy each change separately, repeat the lab test, then compare field data over a suitable observation window with similar device groups and enough samples.
6. Document the change and add a performance regression check for image dimensions, menu bundle size, or layout shifts where practical.

## Key takeaways

- LCP measures loading, INP responsiveness, and CLS visual stability.
- Good targets are LCP ≤ 2.5 s, INP ≤ 200 ms, and CLS ≤ 0.1 at the 75th percentile; confirm current thresholds.
- Field data shows real user experience; lab data helps reproduce and diagnose issues.
- Use Speed Insights by enabling it, installing the framework package, deploying, and checking actual incoming data.
- Measure, make one targeted change, deploy, and compare similar traffic before deciding it worked.

## Official references

- [Vercel: Speed Insights quickstart](https://vercel.com/docs/speed-insights/quickstart)
- [Vercel: Speed Insights metrics](https://vercel.com/docs/speed-insights/metrics)
- [Vercel: Using Speed Insights](https://vercel.com/docs/speed-insights/using-speed-insights)
- [Vercel: Speed Insights package configuration](https://vercel.com/docs/speed-insights/package)
- [Vercel: Speed Insights limits and pricing](https://vercel.com/docs/speed-insights/limits-and-pricing)
- [web.dev: Web Vitals](https://web.dev/articles/vitals)
- [web.dev: Largest Contentful Paint](https://web.dev/articles/lcp)
