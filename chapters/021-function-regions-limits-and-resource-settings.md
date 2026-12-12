# Chapter 021: Function Regions, Limits, and Resource Settings

## What you will learn

A function's location and resource configuration influence latency, reliability, and cost. This chapter explains regions, memory, CPU, maximum duration, bundle size, and concurrency at a practical level. Exact limits change by runtime and plan, so use these notes to understand the concepts and check Vercel's live limits before choosing numbers.

## Place compute near its data

A **region** is a geographic location where a function executes. If a function calls a database in one region while the function runs far away, every network round trip adds latency. A useful default is to place the function close to the primary data source, while considering where users are located and where data is permitted to travel.

A region decision is an architecture choice, not a simple “closer to users is always faster” rule. If most requests need a database in one region, moving the function closer to users but farther from that database can make the request slower. Measure from real requests and account for data residency requirements.

Vercel lets you configure function regions through project settings and supported configuration. The exact properties and availability depend on runtime and plan. Some plans support multiple or failover regions; do not assume that behavior is available to every project.

## Memory and CPU

Memory is the amount of memory available to the function instance. On Vercel, memory configuration is also related to the CPU resources available and billing model. More memory can help a function that legitimately needs to process larger in-memory data or perform CPU work. It does not fix inefficient queries, repeated downloads, or an unbounded loop.

Before increasing memory, inspect what the function does:

- Is it loading an unnecessarily large dependency or dataset?
- Can it stream or process data in smaller chunks?
- Is it waiting on a slow database or third-party API rather than using CPU?
- Can a static asset, cache, or queue remove work from the request path?

Measure the change in Preview and review current usage/pricing documentation. Resource settings can affect cost as well as speed.

## Maximum duration

Maximum duration is the longest time a function may process a request before the platform stops it. If the handler does not respond within its permitted duration, the request can fail with a timeout such as a 504. The defaults and maximums depend on runtime, plan, and features such as Fluid Compute, and those values can change.

Set a duration limit based on the real work the endpoint must complete. A normal data lookup should not require a very long timeout. If a report or export takes a long time, consider asynchronous processing: accept a request, enqueue a job, and let the client check for the result later. Long timeouts are not a substitute for fixing a stuck external API or database query.

In supported configuration, a function's maximum duration can be set for a matching file path. A Next.js App Router handler may instead use a route-segment option such as `maxDuration`; use the current framework-specific docs for the correct mechanism.

## Bundle and request limits

A function deployment includes code, dependencies, and bundled assets. A very large bundle can slow deployment, increase cold-start work, or exceed runtime limits. Keep imports focused and avoid packaging files that the function does not need.

Request and response bodies also have platform limits. For large uploads, a direct-to-object-storage workflow is often more appropriate than routing the entire file through a function. Check current payload size, file descriptor, bundle, and duration limits for your runtime before production design.

## Concurrency and scaling

Concurrency describes how many function invocations can be handled at once. Vercel scales functions based on demand, but sudden traffic, a slow backend, or a burst of expensive work can still cause throttling or errors. A function waiting for an external database connection can contribute to request pileups even when its own code is small.

Protect expensive endpoints with rate limits or abuse controls, set sensible downstream connection behavior, and use a queue for work that does not need to finish before responding. Monitor throttling and timeout errors rather than assuming autoscaling makes every dependency unlimited.

## Example: choose region and timeout for a report route

A report function reads several tables from a database and normally responds in two seconds. The database is hosted in one region. Start by configuring the function near that database, measure request latency, and optimize the queries. A long report that occasionally takes minutes should probably become a background job with a status endpoint rather than increasing the synchronous timeout for every request. Review the result in Preview and watch function metrics.

## Example: a memory-heavy image process

A function resizes user-uploaded images and sometimes runs out of memory. First check image dimensions, whether the entire image set is loaded into memory, and whether a purpose-built image pipeline or direct storage flow fits better. If the workload legitimately needs more memory, test a higher memory setting and compare execution time and usage. Keep uploads within documented payload limits.

## Common mistakes

- **Choosing region only by visitor location:** The database or service call may dominate latency.
- **Increasing duration for a stuck request:** Fix the underlying timeout, query, or external service problem.
- **Increasing memory without measuring:** More resources can affect cost and may not improve I/O-bound work.
- **Assuming plan limits from an old article:** Runtime limits evolve; read the current limits table.
- **Sending large files through a function unnecessarily:** Use direct storage upload patterns when suitable.
- **Ignoring downstream capacity:** Platform autoscaling can increase pressure on an unprepared database.

## Exercises (with answers)

### Exercise 1: Region choice

Your function mostly queries a database in region A, but most visitors live in region B. What should guide the function's region decision?

**Answer:** Measure end-to-end latency and consider the database round trip, user location, replication options, and data residency rules. The closest region to users is not automatically best if every request must travel to a distant database.

### Exercise 2: Timeout

A handler waits forever because an upstream API never returns. Should you simply set the maximum duration to the plan limit?

**Answer:** No. Add reasonable timeouts/cancellation and error handling for the upstream call, and consider retry or asynchronous patterns. A larger maximum only delays failure and may increase resource usage.

### Exercise 3: Memory

A function spends most of its time waiting for a database. Is increasing memory guaranteed to make it faster?

**Answer:** No. More memory may add CPU resources, but I/O latency may dominate. Measure query and network time, and place compute/data appropriately.

### Exercise 4: Large upload

A user needs to upload a large video. Why might direct-to-storage upload be preferable to sending it through a function request body?

**Answer:** Function request/response payload limits and processing overhead can make large uploads unsuitable. A direct storage flow can send the file to the storage service without proxying the full body through the function.

## Challenge: tune a slow API endpoint

An endpoint times out while making four sequential requests to a distant database. Describe a tuning plan before changing function limits.

**One possible answer:** Measure the function and each database request, then check whether the four calls can be combined or safely run concurrently. Confirm database indexes and query size. Consider placing the function closer to the database or using a suitable replica. Add per-request timeouts and clear error handling. If the operation is long-running by nature, move it to a queue and return a job ID. Only adjust memory or duration after measuring and checking current plan/runtime limits, then verify in Preview and monitor production metrics.

## Key takeaways

- Regions affect network distance to both users and data sources.
- Memory, CPU, duration, bundle size, and concurrency are related but solve different problems.
- Optimize the workload before raising resource limits.
- Long tasks may need queues or workflows rather than a long synchronous request.
- Runtime and plan limits change; verify current official tables before sizing production systems.

## Official references

- [Configuring Vercel Functions](https://vercel.com/docs/functions/configuring-functions)
- [Function regions](https://vercel.com/docs/functions/configuring-functions/region)
- [Function duration](https://vercel.com/docs/functions/configuring-functions/duration)
- [Memory and CPU configuration](https://vercel.com/docs/functions/configuring-functions/memory)
- [Function limits](https://vercel.com/docs/functions/limitations)
