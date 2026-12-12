# Chapter 022: Streaming, Background Work, and `waitUntil`

## What you will learn

Streaming sends a response in pieces as data becomes available. Background work lets a function return a response before a non-critical side task finishes. This chapter explains when to stream, when to use `waitUntil` or a framework helper, and why short background tasks are not the same as a durable job queue.

## Streaming: send data as it is ready

Without streaming, a server may wait until all work is complete before sending a response. With streaming, the client can begin receiving and displaying chunks sooner. This is useful for generated text, large data transformations, or interfaces that can show partial results. Vercel supports streaming responses for functions, subject to runtime and function-duration behavior.

A simple web-standard response stream can be created like this:

```ts
export function GET() {
  const encoder = new TextEncoder();
  const stream = new ReadableStream({
    start(controller) {
      controller.enqueue(encoder.encode("First chunk\n"));
      controller.enqueue(encoder.encode("Second chunk\n"));
      controller.close();
    },
  });

  return new Response(stream, {
    headers: { "Content-Type": "text/plain; charset=utf-8" },
  });
}
```

This example emits two chunks immediately. Real streams usually produce each chunk as asynchronous work finishes and handle errors, cancellation, and backpressure. The client must also know how to interpret the response format. Plain text, Server-Sent Events, and framework-specific AI streams are different protocols; set the right response headers and use a matching client parser.

Streaming can improve perceived speed, but it does not make the work free or unlimited. The function remains subject to its runtime and duration constraints while the stream is active. Long-running streams can increase resource use and should be designed with disconnect handling and clear error behavior.

## Background work after the response

Some tasks are useful but not necessary to construct the immediate response. Examples include sending analytics, recording a non-critical log event, or updating a cache. Waiting for such work can make the user wait unnecessarily.

For supported functions, Vercel's `waitUntil` helper can register a Promise to continue for the lifetime of the function invocation after the response is sent. In Next.js 15.1 and newer, Vercel's current docs recommend the framework's built-in `after()` function for this use case. Other frameworks or earlier versions may use `waitUntil` from `@vercel/functions`.

Illustrative `waitUntil` usage:

```ts
import { waitUntil } from "@vercel/functions";

export function GET() {
  waitUntil(
    fetch("https://analytics.example.test/event", { method: "POST" })
      .catch((error) => console.error("Analytics task failed", error)),
  );

  return new Response("ok");
}
```

Use real error handling and avoid logging secrets or personal payloads. `waitUntil` extends work only within the function's lifecycle and maximum duration. If the function times out, the task can be terminated.

## Critical work must finish before success

If a result is required for the response or for correctness, await it before returning success. For example, if an API says “your order has been created,” the order record must be safely written before the handler reports success. Do not place the primary database write in fire-and-forget code and hope it finishes later.

A useful distinction:

| Work type | Pattern |
|---|---|
| Needed to answer the request | Await it and handle failure before responding |
| Small, non-critical side effect | `waitUntil` or supported `after()` helper |
| Durable, retryable, long-running job | Queue or workflow with persistent job state |
| Incremental output for the user | Stream a response using a supported protocol |

`waitUntil` is not a durable queue. It does not provide the full guarantees of persistent storage, retries, dead-letter handling, or job inspection. Use a queue or workflow for tasks that must survive a function termination or need reliable retries.

## Choosing between streaming and background work

Streaming keeps the request open and delivers partial results to the client. Background work returns a response and continues a side task separately within the invocation lifecycle. Choose streaming when the user benefits from seeing progress or partial output. Choose a background helper when the result does not need to be in the response and the task is short and non-critical. Use a queue for durable work.

For example, an AI answer that should appear token by token is a streaming use case. Sending a page-view metric after rendering can be a background side effect. Generating and emailing a large report hours later should be a durable asynchronous job, not a long `waitUntil` promise.

## Cancellation and cleanup

A client can close a tab or cancel a request. For some Node.js function setups, Vercel documents support for request cancellation when explicitly configured. If your work calls another service, use an `AbortController` or the framework's cancellation support to stop unnecessary downstream work where appropriate. Any work that must complete after cancellation should use a documented lifecycle helper or durable system.

Do not assume every runtime handles cancellation in the same way. Check the current runtime documentation and test with the selected framework. Clean up streams, database connections, and listeners when work finishes or the client disconnects.

## Example: stream a generated explanation

A user asks for a long generated explanation. The server calls a model that returns chunks. The function forwards each chunk using the model SDK or a supported stream protocol, and the client renders incoming data. The route must handle model errors, request cancellation, and the function's duration. Do not send private prompt data to logs, and rate-limit expensive public endpoints.

## Common mistakes

- **Fire-and-forget with no lifecycle helper:** The function may end before the task completes.
- **Using `waitUntil` for durable work:** A timeout can terminate the task; use a queue/workflow when retries matter.
- **Returning success before a critical write:** Await the required data operation first.
- **Streaming without a client protocol:** The client needs matching parsing logic and response headers.
- **Ignoring disconnects:** Stop unnecessary upstream work when the client cancels where supported.
- **Assuming longer duration is unlimited:** Streaming and background promises still consume the function's invocation lifetime.

## Exercises (with answers)

### Exercise 1: Choose a pattern

A user expects text to appear as an AI response is generated. Should the server wait for the entire answer or stream chunks?

**Answer:** Stream chunks if the model and client support a compatible streaming protocol. This can show useful output earlier while still handling errors and cancellation.

### Exercise 2: Critical database write

A checkout endpoint must save an order before telling the customer it succeeded. Should the write run only inside `waitUntil`?

**Answer:** No. The order write is critical to the response and should complete successfully before returning a success status.

### Exercise 3: Analytics call

A small non-critical analytics event should not delay a page response. What helper can support it?

**Answer:** Use `waitUntil` where supported, or the recommended framework helper such as Next.js `after()` for supported versions. Handle failures safely.

### Exercise 4: Hour-long report

Can a long report that must reliably finish hours later be safely delegated to `waitUntil`?

**Answer:** No. Use a durable queue or workflow with persisted status and retry handling; `waitUntil` remains bounded by the function's maximum duration.

## Challenge: design a streamed response with telemetry

An endpoint streams generated text and records a usage metric. Describe which work belongs in the stream and which can happen after the response.

**One possible answer:** Stream the generated text to the client using a documented response format and handle model errors and cancellation. Record the usage metric as a small non-critical side effect with `waitUntil` or the framework's `after()` helper, catching failures. If billing or usage accounting must be guaranteed before granting service, persist that critical record synchronously or use a durable system before treating the request as successful. Never rely on an unbounded background promise.

## Key takeaways

- Streaming sends response chunks early; background work runs after a response within the function lifecycle.
- Await tasks required for correctness before returning success.
- `waitUntil` and `after()` are suitable for small side effects, not durable long jobs.
- Use queues/workflows when retries, persistence, or hours-long execution matter.
- Handle client cancellation, errors, and duration limits explicitly.

## Official references

- [Streaming Vercel Functions](https://vercel.com/docs/functions/streaming-functions)
- [`@vercel/functions` API reference](https://vercel.com/docs/functions/functions-api-reference/vercel-functions-package)
- [Function duration settings](https://vercel.com/docs/functions/configuring-functions/duration)
- [Vercel Functions API reference](https://vercel.com/docs/functions/functions-api-reference)
- [Function invocation timeout](https://vercel.com/docs/errors/function_invocation_timeout)
