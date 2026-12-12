# Chapter 030: Queues and Asynchronous Workflows

## What you will learn

Some work should not hold a visitor's HTTP request open. Sending a welcome email, generating a large report, or resizing many uploads can take time or fail temporarily. A queue or durable workflow lets an application accept the request, save the work for later, and process it separately. This chapter introduces Vercel Queues, retries, idempotency, consumer groups, and Vercel Workflow, then explains when to choose each approach.

## Why move work out of a request?

An HTTP request is usually expected to finish quickly. If it waits on several external services, a timeout or client disconnect can leave the user unsure whether the work happened. A queue separates acceptance from processing:

1. The application validates the user's request and records the business operation.
2. It publishes a small message describing the work.
3. A consumer handles the message independently.
4. The application reports job status through a page or notification.

For example, an export endpoint can return `202 Accepted` with a job ID, while a worker generates the CSV and stores it for download. The user does not need to keep the browser open while the work runs.

Do not enqueue before validating authorization. A queued message is not a substitute for checking that the user may request the task. Also decide what happens if the database write succeeds but message publishing fails, or vice versa. A transactional outbox is a common pattern: write the business record and an outbox event in one database transaction, then publish pending outbox events with a worker.

## Queues versus Workflows

Vercel Queues is a lower-level message system. You publish to a topic; one or more independent consumer groups process messages. It fits event delivery, fan-out, buffering, and direct control over consumption.

Vercel Workflow is a higher-level model for a durable sequence of steps, waits, and retries. Use it when the business task is naturally a multi-step process, such as “charge, generate a document, wait for approval, then notify.” Workflow stores execution progress so completed steps do not need to be repeated after a later step fails.

| Need | Starting point |
|---|---|
| Deliver an event to independent handlers | Queue topic with separate consumer groups |
| Buffer traffic and process work asynchronously | Queue |
| Orchestrate named steps with sleeps and durable state | Workflow |
| One small side effect after a normal response | A bounded post-response task may be enough; see Chapter 022 |
| Run a task at a calendar time | Scheduler/Cron, which may enqueue a job |

Vercel Queues is currently documented as Beta. Review current availability, APIs, limits, and pricing before building a critical production dependency.

## Vercel Queues: publish a message

Install the JavaScript SDK and link your project. The Vercel Queues SDK uses Vercel's environment credentials; locally, the current quickstart uses `vercel link` and `vercel env pull`. Check the official guide for the exact Node.js version and setup requirements.

```bash
pnpm add @vercel/queue
vercel link
vercel env pull
```

A route can validate an order request and publish a small payload:

```ts
// app/api/orders/route.ts
import { send } from "@vercel/queue";

export async function POST(request: Request) {
  const user = await requireSignedInUser();
  const body = await request.json() as { orderId?: string };

  if (!body.orderId) {
    return Response.json({ error: "orderId is required" }, { status: 400 });
  }

  const order = await findOrderForUser(body.orderId, user.id);
  if (!order) {
    return Response.json({ error: "Order not found" }, { status: 404 });
  }

  const { messageId } = await send("orders", {
    orderId: order.id,
    action: "fulfill",
  }, {
    idempotencyKey: `fulfill-${order.id}`,
  });

  return Response.json({ accepted: true, messageId }, { status: 202 });
}
```

The helper names are application-specific; the `send` call and idempotency option follow the current SDK reference. Do not include secrets, entire database records, payment details, or unnecessary personal data in queue payloads. Prefer stable identifiers and look up authorized details in the consumer. Idempotency keys can deduplicate publishing during their documented retention window, but they do not make downstream consumer side effects exactly once.

## Create a push consumer

In push mode, Vercel invokes a private consumer endpoint when a message is available. Configure the consumer trigger and implement a handler:

```json
{
  "functions": {
    "app/api/queues/fulfill-order/route.ts": {
      "experimentalTriggers": [
        { "type": "queue/v2beta", "topic": "orders" }
      ]
    }
  }
}
```

```ts
// app/api/queues/fulfill-order/route.ts
import { handleCallback } from "@vercel/queue";

export const POST = handleCallback(async (message, metadata) => {
  const order = await loadOrder(message.orderId);
  if (!order || order.status === "fulfilled") return;

  await fulfillOrderIdempotently(order, {
    idempotencyKey: `fulfill-${order.id}`,
  });
  await markOrderFulfilled(order.id);

  console.info("Order fulfilled", {
    messageId: metadata.messageId,
    orderId: order.id,
    deliveryCount: metadata.deliveryCount,
  });
});
```

With the SDK's push handler, successful completion acknowledges the message; throwing from the handler signals failure and causes retry behavior. The consumer is configured as a private queue trigger rather than a normal public URL. Follow the current SDK documentation when adding the trigger because the configuration is marked experimental in the documented example.

## Understand delivery and retries

Vercel Queues provides **at-least-once delivery**. A message can arrive more than once, for example if a worker completes an external action but fails before acknowledging the message. Write consumers so repeats are safe. For a payment, use the payment provider's idempotency feature. For a database update, use a unique job key or a conditional state transition. For email, save a durable sent-event record or use a provider-supported deduplication key.

Messages use a visibility timeout (also called a lease). Once a consumer receives a message, it is temporarily hidden from other consumers in that group. If the consumer acknowledges before the timeout, processing is complete for that group. If it crashes or fails to acknowledge, the message becomes available again. Ensure the processing duration fits the lease or use the SDK/API mechanism to extend it. The SDK and raw HTTP API can use different defaults, so do not assume a timeout from one applies to the other.

Queues retries failed messages, but there is no built-in dead-letter queue in the current documentation. Define an application-level policy for repeatedly failing (“poison”) messages: inspect delivery count, log a safe error, alert an operator, and eventually acknowledge or move the message to a separate quarantine topic/table according to business needs. Do not silently discard a payment or customer request.

The queue provides approximate, not strict FIFO, ordering. Retried messages may arrive after newer messages. If ordering matters, include sequence numbers or entity versions and make the consumer detect out-of-order events. Do not use queue arrival order as the sole source of business truth.

## Consumer groups and fan-out

Each consumer group tracks its own progress. Suppose an `order-created` topic has two groups: one sends a receipt and another updates analytics. Each group can receive the event independently. A failure in the email group need not block analytics. Use separate groups for distinct processing responsibilities; if two workers belong to the same group, they share work rather than each receiving every event.

Messages are retained for a configured period. New consumer groups may be able to replay retained messages, depending on mode and current product behavior. This can support backfills, but replaying old events can repeat side effects. Make handlers idempotent and check current docs for retention and replay rules.

## When to use polling mode

Push mode is convenient when Vercel invokes a registered function. Poll mode lets a process receive messages on its own schedule or outside a Vercel deployment. It can fit a custom worker, local integration, or an environment where the application controls polling. Polling introduces responsibility for loop scheduling, visibility leases, acknowledgments, concurrency, and shutdown. Prefer the SDK unless you have a reason to call the raw API; raw API defaults and lease behavior may differ.

## Durable multi-step work with Workflow

Use Workflow when a task is more than one independent message handler. For example, onboarding might create an account, provision a resource, wait for the user to confirm email, then send a welcome notification. A durable workflow can persist step progress and resume after interruption. Each step should still be designed carefully: an external service can succeed while the workflow fails to record the result, so idempotency is still important.

Think of a workflow as a program with durable checkpoints, not as one enormous function that runs without limits. Split work into meaningful steps, keep each step within its runtime constraints, pass small serializable values between steps, and use explicit error handling for permanent versus retryable failures. Workflow APIs and SDK versions evolve quickly; use the current Workflow documentation and test recovery behavior in a non-production project.

## Observability and operational habits

Track queue depth or pending messages, oldest-message age, delivery attempts, processing duration, and failure rate. Include message IDs and business record IDs in structured logs, but avoid secrets and unnecessary personal data. Alert when a queue stops progressing or when retry counts rise.

For a job users can see, persist state such as `queued`, `processing`, `complete`, and `failed`, plus a short safe error code. Do not make the UI wait on a long queue consumer. Give operators a replay or repair path, but protect it and make reprocessing idempotent.

## Exercises (with answers)

1. **A request generates a report in 40 seconds. What should the API return after enqueuing it?**
   **Answer:** It can return `202 Accepted` with a job identifier, then let the client poll a status endpoint or receive a notification when the report is ready.

2. **Why can an order fulfillment consumer receive the same message twice?**
   **Answer:** Queues is at-least-once. A crash or lost acknowledgment can cause redelivery even if part of the work already happened.

3. **A topic should send each order event to both email and analytics processors. How should these be configured?**
   **Answer:** Use independent consumer groups, one for email and one for analytics, so each group receives its own copy of the topic's events.

4. **When is Workflow a better fit than a plain Queue consumer?**
   **Answer:** When the business process has durable multi-step state, waits, or step-level retries, rather than one independent event handler.

5. **A consumer's delivery count keeps increasing. What should the team do?**
   **Answer:** Inspect safe logs and the failing payload, determine whether the error is transient or permanent, alert appropriately, and apply an application-level quarantine/acknowledgment policy. There is no built-in DLQ in current Queues docs.

## Challenge: make a thumbnail job retry-safe

When a user uploads an image, enqueue a `create-thumbnail` message. A consumer downloads the source, creates two thumbnail sizes, stores them, and updates the database. Make the process safe if it stops after writing one thumbnail or after updating storage but before acknowledging the message.

### One possible solution

1. Save an upload record with a stable ID and state `pending`; publish `{ uploadId }` with idempotency key `thumbnail-${uploadId}`.
2. The consumer loads the record, verifies it is still eligible, and derives deterministic destination keys such as `thumbnails/{uploadId}/small.webp` and `large.webp`.
3. Write each output idempotently (overwrite the same deterministic key or check whether the expected version already exists), then mark the database record complete using a conditional state update.
4. If execution stops, a retry repeats the steps. Existing outputs are reused or safely overwritten; the completion update is idempotent.
5. If the source is permanently invalid, mark the record failed with a safe reason and follow an application-level quarantine policy rather than retrying forever.
6. Monitor delivery count, processing time, and pending age; test a simulated failure between every pair of side effects.

## Key takeaways

- Queues decouple a request from asynchronous message processing; Workflow is better for durable multi-step orchestration.
- Vercel Queues provides at-least-once delivery, so consumers must be idempotent.
- Visibility leases, retries, approximate ordering, retention, and no built-in DLQ all affect design.
- Keep payloads small, validate and authorize before enqueueing, and monitor progress.
- Check the current Beta documentation, SDK version, and limits before relying on a platform feature.

## Official references

- [Vercel: Queues](https://vercel.com/docs/queues)
- [Vercel Queues: Quickstart](https://vercel.com/docs/queues/quickstart)
- [Vercel Queues: Concepts](https://vercel.com/docs/queues/concepts)
- [Vercel Queues: JavaScript SDK](https://vercel.com/docs/queues/sdk)
- [Vercel Queues: Poll mode](https://vercel.com/docs/queues/poll-mode)
- [Vercel Queues: Observability](https://vercel.com/docs/queues/observability)
- [Vercel: Workflow](https://vercel.com/docs/workflow)
- [Vercel: Background workers](https://vercel.com/docs/background-workers)
