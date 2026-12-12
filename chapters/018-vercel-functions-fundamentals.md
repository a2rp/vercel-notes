# Chapter 018: Vercel Functions Fundamentals

## What you will learn

A Vercel Function runs server-side code in response to a request or another supported trigger. Functions let an application validate input, read protected credentials, query a data source, and return a response without managing a traditional always-on server. This chapter introduces the request lifecycle and a small HTTP handler.

## What a function does

A browser requests a URL. Based on the deployed application and its routing, Vercel sends the request to a matching function. The function reads the request, performs work, and returns an HTTP response. That work might include checking authentication, calling a database, or contacting another API.

A simple web-standard handler can look like this:

```ts
export default {
  fetch(request: Request) {
    return new Response("Hello from a Vercel Function!");
  },
};
```

The exact file location and export shape depend on the framework or runtime. Vercel's current docs show this web-handler pattern for a function in `api/hello.ts`. Frameworks may use their own conventions; for example, a Next.js App Router endpoint uses a `route.ts` file with named HTTP method handlers. Always follow the guide for the framework you are deploying.

A JSON response example using a framework-style route handler is:

```ts
export async function GET() {
  return Response.json({ message: "Hello" });
}
```

This sample returns a small static object. A real endpoint should have a clear contract, appropriate status codes, error behavior, and any required authentication.

## A request lifecycle

A function invocation commonly follows these steps:

1. Receive the HTTP method, URL, headers, and optional body.
2. Validate that the request is allowed and its input is well-formed.
3. Perform server-side work such as a database query.
4. Convert the result into an HTTP status, headers, and body.
5. Log safe diagnostic context and return promptly.

Vercel handles the underlying execution environment and scaling. That does not remove the need to write efficient code, protect data, handle failures, or understand the function's runtime and limits. Function instances may be reused or scaled according to platform behavior; do not rely on in-memory process state as durable storage or as the only source of truth.

## Choose what belongs in a function

Functions are useful for work that needs a server-side environment:

- reading secret environment variables;
- validating a submitted form;
- checking a user session or permission;
- querying a database or storage service;
- calling a private third-party API;
- returning personalized or frequently changing data.

Static HTML, CSS, images, and other files that do not need request-time logic can often be served as static assets. Use the simplest model that meets the requirement. Running every static page through a function can add unnecessary work, while putting secret-dependent logic in browser code exposes it to visitors.

## Keep endpoints secure

Treat every function URL as an API endpoint. The browser is not a trusted caller: users can change parameters, replay requests, and send unexpected payloads. Validate input on the server, enforce authorization for each protected resource, and avoid returning fields the caller should not see.

Do not assume that hiding a button in the UI protects an endpoint. If a request changes an account, file, or payment state, the function must check who is asking and whether they are allowed to make that change. Use HTTPS, safe secrets, and careful error messages that do not leak internal details.

For request bodies, set size and content expectations according to the current platform limits. Do not accept arbitrary large uploads through a function if object storage or a direct upload workflow is more appropriate. See the limits and storage chapters before building such a system.

## Errors and responses

Return appropriate status codes rather than `200` for every outcome. Typical concepts include:

- `200` for a successful read;
- `201` when a resource is created;
- `400` for invalid request data;
- `401` when authentication is missing or invalid;
- `403` when the caller is authenticated but forbidden;
- `404` when the resource does not exist or should not be revealed;
- `500` for an unexpected server failure.

The correct choice depends on the API contract. Handle predictable errors explicitly and log unexpected failures with enough context to investigate, but never log credentials or sensitive payloads. Return a generic safe message to the client while keeping private diagnostic details server-side.

## Performance and data location

A function usually runs in a selected region. Requests may be routed through the Vercel CDN, but the function's data source still matters. A function far from its database can spend more time waiting on network round trips than running code. Place compute close to the data source when possible, or use data replication and caching designed for your consistency requirements.

Avoid doing lengthy synchronous work during a user request if it can be handled by a queue, background process, or workflow. Function duration, concurrency, memory, and runtime limits vary by plan and current configuration; do not rely on old numeric limits copied from a tutorial.

## Local test and deployment

Develop with your framework's local dev server when it supports the function pattern. Use `vercel dev` when you need the local Vercel behavior supported by your project. Then create a preview deployment and test the real route. Cloud networking, environment settings, and runtime behavior can differ from local execution.

A sensible test sequence is:

1. Call the handler with valid input.
2. Call it with missing or malformed input.
3. Test an unauthorized request.
4. Test the data source being unavailable.
5. Inspect safe logs and response codes.
6. Repeat on a Preview deployment using Preview configuration.

## Common mistakes

- **Assuming every function uses the same file convention:** Frameworks have distinct route handlers and runtimes.
- **Trusting browser validation:** Repeat validation on the server.
- **Using memory as a database:** Function instances can be reused, replaced, or scaled independently.
- **Returning internal errors verbatim:** Keep stack traces and secrets out of client responses.
- **Running long work synchronously:** Consider queues or background execution when the response does not need to wait.
- **Ignoring region/data distance:** Slow external requests can dominate function latency.
- **Assuming local success proves production success:** Test a Preview deployment with the intended environment values.

## Exercises (with answers)

### Exercise 1: Client or server?

Where should code that reads a private database password run?

**Answer:** In trusted server-side code such as a function, reading the secret from an environment variable. Never place it in browser JavaScript.

### Exercise 2: Validate input

A function receives `?page=abc`, but `page` must be a positive integer. What should the handler do?

**Answer:** Parse and validate the value on the server, then return a clear client error such as `400` for invalid input. Do not trust a browser form to enforce it.

### Exercise 3: Durable state

Can an in-memory array in one function instance be the durable source of truth for user records?

**Answer:** No. Function instances may scale, be replaced, or run independently. Use a database or other durable storage service.

### Exercise 4: Function is slow

The function spends most of its time waiting for a database located far away. Name one improvement to investigate.

**Answer:** Place the function closer to the data source, reduce round trips, or use an appropriate data/cache architecture while preserving consistency requirements.

## Challenge: design a safe contact endpoint

A contact form sends a name, email address, and message. Describe a basic function design.

**One possible answer:** Accept only the intended HTTP method and content type. Validate and limit every field on the server, reject malformed or oversized data, and apply abuse controls. Store or forward the message through a server-side integration using a secret environment variable. Do not return the secret or internal exception. Return a clear success status, log a safe request identifier, and test valid, invalid, unauthorized, and repeated submissions in Preview.

## Key takeaways

- Functions run server-side and respond to requests or supported triggers.
- Handler conventions depend on the framework and runtime.
- Validate inputs and permissions on the server; browser checks are not security controls.
- Use durable storage for durable state, and keep secrets out of client code and logs.
- Test performance, regions, limits, and behavior in a hosted Preview.

## Official references

- [Vercel Functions overview](https://vercel.com/docs/functions)
- [Getting started with Vercel Functions](https://vercel.com/docs/functions/quickstart)
- [Functions API reference](https://vercel.com/docs/functions/functions-api-reference)
- [Configuring Functions](https://vercel.com/docs/functions/configuring-functions)
- [Function limitations](https://vercel.com/docs/functions/limitations)
