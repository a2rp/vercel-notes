# Chapter 020: API Routes, Requests, Responses, and Validation

## What you will learn

An API route is a URL where your application accepts structured requests and returns structured responses. In a Vercel Function, the route handler usually receives an HTTP request and creates an HTTP response. This chapter covers methods, path/query data, JSON bodies, validation, and safe error handling.

## Routes depend on the framework

Vercel supports standard web request/response handlers, but frameworks decide how files map to URLs. A framework may use a file in `api/`, an App Router `route.ts`, or another documented convention. Check the function/runtime guide for your framework before creating a handler.

A basic TypeScript route handler can respond to GET:

```ts
export function GET(request: Request) {
  const url = new URL(request.url);
  const name = url.searchParams.get("name") ?? "learner";

  return Response.json({ message: `Hello, ${name}` });
}
```

A request such as `/api/hello?name=Asha` returns JSON like `{"message":"Hello, Asha"}`. Query values come from the URL and are untrusted input; encode and validate them before using them in database queries, file names, or HTML.

## HTTP methods

HTTP methods describe the kind of operation a client requests:

- `GET` reads data and should not change server state.
- `POST` submits data or creates a resource.
- `PUT` commonly replaces a resource representation.
- `PATCH` commonly updates part of a resource.
- `DELETE` requests removal.

Your API contract may use a different design, but document it consistently. Do not implement a state-changing action through `GET`; links, previews, caches, and crawlers may request GET URLs without the user intending to make a change.

Frameworks often let you export a handler for each method. If a method is unsupported, return or configure the framework's expected method response. Do not assume the platform automatically enforces your desired business rules.

## Read and validate a JSON body

A POST handler may parse JSON and validate the shape:

```ts
export async function POST(request: Request) {
  let body: unknown;

  try {
    body = await request.json();
  } catch {
    return Response.json({ error: "Request body must be valid JSON" }, { status: 400 });
  }

  if (
    typeof body !== "object" ||
    body === null ||
    !("title" in body) ||
    typeof body.title !== "string" ||
    body.title.trim().length === 0
  ) {
    return Response.json({ error: "A title is required" }, { status: 400 });
  }

  return Response.json({ ok: true }, { status: 201 });
}
```

This example shows the idea, not a complete production validator. In a real app, define the accepted schema, maximum lengths, allowed values, and normalization rules. A validation library may help, but server-side validation is still required even if the browser uses the same schema.

Handle malformed JSON separately from a valid JSON value with the wrong shape. Both are client errors, but their messages can help the caller correct the request. Do not return internal stack traces or database errors.

## Request parts

A `Request` contains a URL, method, headers, and possibly a body. Use `new URL(request.url)` for path and query parsing. Inspect `Content-Type` if the endpoint expects JSON. Check required authorization independently of the body. A valid payload does not prove the caller has permission to act.

For example, a route might require a title and a signed-in user. The order is generally:

1. Authenticate the caller.
2. Authorize access to the requested resource.
3. Parse and validate request data.
4. Perform the operation.
5. Return the minimum information needed by the client.

The exact order can vary to prevent information leaks or reduce wasted work, but every protected operation must enforce authorization on the server.

## Responses and status codes

An HTTP response has a status code, headers, and optional body. Use JSON helpers where supported, or construct a `Response` directly. Common status codes include:

- `200 OK`: successful read or action with a response body.
- `201 Created`: a resource was created.
- `204 No Content`: success with no body.
- `400 Bad Request`: malformed or invalid request.
- `401 Unauthorized`: credentials are missing or invalid.
- `403 Forbidden`: the caller cannot perform this action.
- `404 Not Found`: resource does not exist or should not be disclosed.
- `409 Conflict`: request conflicts with current state.
- `500 Internal Server Error`: unexpected server-side problem.

Choose codes based on your API contract. Keep response bodies consistent, for example `{ "error": "..." }` for failures. Avoid returning private database fields just because they are easy to serialize.

## Security and reliability checks

- Validate all client-controlled values on the server.
- Enforce authentication and authorization for every protected action.
- Limit body sizes and accepted content types.
- Use parameterized database queries rather than building SQL with strings.
- Add rate limiting or abuse controls for public expensive operations.
- Consider idempotency for operations that could be repeated after a network timeout, such as creating a payment or order.
- Do not log credentials, full payment data, or unnecessary personal information.

Large payloads may exceed function limits. For file uploads, use a direct-to-storage pattern or another documented flow rather than sending large files through an API handler. Check current limits before designing an endpoint.

## Example: list and create tasks

A task API could use `GET /api/tasks` to return the caller's task list and `POST /api/tasks` to create one. Both handlers should authenticate the caller. The GET query should be limited and paginated; the POST body should validate the task text. The database query must filter by the authenticated user's ID, not by an arbitrary `userId` supplied by the browser.

This illustrates an important rule: validation checks whether input has an acceptable shape; authorization checks whether the caller is allowed to use it. You usually need both.

## Common mistakes

- **Trusting TypeScript types at runtime:** Types disappear when requests arrive. Validate actual values.
- **Parsing JSON without error handling:** Invalid JSON can throw and become an unexpected server error.
- **Using GET for mutations:** Crawlers or caches can trigger requests unexpectedly.
- **Treating authentication as authorization:** A signed-in user may still lack access to a particular record.
- **Returning raw exceptions:** This exposes internal details and can leak secrets.
- **Returning success for invalid data:** Clear status codes make clients and monitoring easier to reason about.

## Exercises (with answers)

### Exercise 1: Choose a method

A browser wants to retrieve a list of published articles without changing data. Which method is appropriate?

**Answer:** `GET`.

### Exercise 2: Invalid JSON

`request.json()` throws because the body is malformed. What kind of response should an API normally return?

**Answer:** A client error such as `400 Bad Request`, with a safe message explaining that the JSON body is invalid.

### Exercise 3: Validate versus authorize

A request includes a valid numeric `userId`, but the current user is not allowed to view that user's account. Is validation enough?

**Answer:** No. The handler also needs server-side authorization, and should return an appropriate forbidden or not-found response according to the API's privacy design.

### Exercise 4: Create response

Which common status code indicates that a new resource was successfully created?

**Answer:** `201 Created`.

## Challenge: design a create-task endpoint

Design the high-level behavior for `POST /api/tasks` with a JSON body containing `title`.

**One possible answer:** Require an authenticated user, parse JSON inside error handling, verify `title` is a string with a non-empty trimmed value and an acceptable length, and reject unsupported content types or oversized bodies. Create the task using the authenticated user's ID from the trusted session, not a user ID from the body. Return `201` with only the new task's safe fields. Return `400` for invalid input, `401` for missing authentication, and a safe `500` response for unexpected errors. Test valid, malformed, empty-title, unauthorized, and repeated requests in Preview.

## Key takeaways

- API route file conventions depend on the framework.
- Use HTTP methods consistently and avoid state changes through GET.
- Parse and validate real request data at runtime; static types alone are not validation.
- Authenticate and authorize on the server before touching protected data.
- Return deliberate status codes and safe response bodies.

## Official references

- [Vercel Functions API reference](https://vercel.com/docs/functions/functions-api-reference)
- [Vercel Functions quickstart](https://vercel.com/docs/functions/quickstart)
- [Function limitations](https://vercel.com/docs/functions/limitations)
- [Vercel Functions overview](https://vercel.com/docs/functions)
