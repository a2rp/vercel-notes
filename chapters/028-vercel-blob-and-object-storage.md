# Chapter 028: Vercel Blob and Object Storage

## What you will learn

Vercel Blob stores files such as images, videos, PDFs, and exports outside your application's deployment bundle. This chapter explains when object storage is a good fit, how to create a store, upload from server or browser, choose public or private access, save file metadata, and clean up objects safely. It also covers request-size constraints, access control, and the difference between a blob and a database record.

## What object storage is

Object storage saves a file as an object identified by a key or pathname. The object contains bytes plus metadata such as content type and upload date. It is designed for large or numerous files, rather than relational joins and multi-row transactions. A database record might store the owner, title, access policy, and blob URL; the actual image bytes live in Blob.

Good fits include user-uploaded avatars, product photos, generated reports, audio, and video. A small setting such as “dark mode enabled” belongs in a database or configuration store, not a blob. Vercel Blob provides a promise-based SDK, unique URLs, and integration with Vercel projects. It supports public and private stores; the choice affects how files may be retrieved and must be made intentionally.

## Create and connect a Blob store

In the Vercel project, open Storage and create a Blob store. Select the access mode required by the files, connect the store to the intended project and environments, and review the generated credentials. For local development, use the Vercel CLI to link the project and pull environment variables, following the current CLI guide. The SDK commonly uses `BLOB_READ_WRITE_TOKEN`; newer private Blob behavior may use platform-managed short-lived credentials in deployed functions. Follow the current setup instructions for your store and SDK version rather than assuming one token model applies to all projects.

Install the SDK:

```bash
pnpm add @vercel/blob
```

The token has permission to perform storage actions. Keep it on the server, never include it in browser JavaScript, source control, screenshots, or logs. Use least privilege where the provider and workflow support it. Store credentials in the right Vercel environments and rotate them if exposed.

## Server-side upload for small files

For a relatively small file, a server endpoint can receive a multipart form and upload to Blob. Vercel Functions have a request-body limit; Vercel documentation states a 4.5 MB limit for function request bodies. For larger files, use the direct client-upload flow described later rather than proxying all bytes through a function.

An illustrative Next.js App Router route might look like this:

```ts
// app/api/avatar/route.ts
import { put } from "@vercel/blob";

export async function POST(request: Request) {
  const user = await requireSignedInUser(); // application-specific
  const formData = await request.formData();
  const file = formData.get("file");

  if (!(file instanceof File)) {
    return Response.json({ error: "Choose a file" }, { status: 400 });
  }
  if (file.size > 2_000_000) {
    return Response.json({ error: "File is too large" }, { status: 413 });
  }
  if (!["image/jpeg", "image/png", "image/webp"].includes(file.type)) {
    return Response.json({ error: "Unsupported file type" }, { status: 415 });
  }

  const blob = await put(`avatars/${user.id}/${file.name}`, file, {
    access: "public",
    addRandomSuffix: true,
    contentType: file.type,
  });

  await saveAvatarRecord({ userId: user.id, url: blob.url });
  return Response.json({ url: blob.url });
}
```

This is a teaching sketch; helper functions are application-specific. In production, do not trust a browser's `Content-Type` value as proof of file contents. Check a size limit, allowlist expected formats, inspect the actual file signature where needed, and consider virus scanning or image decoding for untrusted uploads. Generate safe path components on the server instead of accepting an arbitrary path. Handle upload failures and database failures: an uploaded object can exist even if saving its database record fails, so decide how to retry or remove orphaned objects.

The example uses `access: "public"` because an avatar intended for everyone to see may be public. A unique or hard-to-guess URL is not an authorization system. Anyone who obtains a public blob URL can access the object. Never place confidential documents in a public store.

## Private objects and authorized downloads

Private Blob is appropriate for files that should only be delivered after authorization, such as invoices or private exports. Your server should authenticate the user, verify that the user is allowed to access that file, and then use the private Blob SDK flow documented for the installed SDK to retrieve or serve it. Keep the storage token server-side. Do not turn a private file into a public URL or return a long-lived credential to the browser as a shortcut.

Private storage details depend on SDK version and deployment environment. Vercel's current documentation describes project-scoped short-lived OIDC-based access for deployed functions in supported configurations, while local development and some external deployments may require explicit tokens. Review the private-storage setup guide and test unauthorized requests. A database record associating `blob.pathname` with an owner is useful, but your server must still check ownership on every access.

## Direct client uploads for larger files

For large files, a browser can upload directly to Blob. Your server first authorizes the user and creates a short-lived upload token with restrictions such as allowed content types and a randomized suffix. The bytes then travel from the browser to Blob without passing through the function request body. In Next.js, the `@vercel/blob/client` package provides `upload()` and a server `handleUpload()` helper. Exact signatures can evolve; use the current client-upload guide.

The security design matters more than the UI:

1. Require a signed-in user and authorize the requested upload purpose before issuing a token.
2. Allow only intended content types, size ranges, and path prefixes.
3. Generate a safe server-controlled pathname, with a random suffix to avoid accidental overwrites.
4. Verify the completed upload and associate the resulting object with the authenticated user in your database.
5. Reject or quarantine suspicious files and do not trust client-supplied ownership metadata.

An upload token does not mean “anyone may upload anything.” Avoid an anonymous token route with broad content and path permissions; it can be abused to create storage and bandwidth costs. If you use an upload-completed callback, protect its processing and make it idempotent because delivery may be retried. Local callbacks may need a publicly reachable development tunnel; localhost cannot be called by Vercel's remote callback service.

## Store metadata in the right place

Keep searchable application metadata in a database: owner ID, original filename, safe display name, MIME type, size, upload time, and blob pathname or URL. Keep the bytes in Blob. On a user request, look up the metadata, check access rights, and then serve the object according to its public/private mode. This separation makes it possible to list a user's files without scanning the entire blob store.

Do not treat the original filename as a safe object key. Filenames may contain path separators, Unicode tricks, duplicate names, or misleading extensions. Use generated identifiers and store the original name separately after validation.

## Delete, list, copy, and costs

The SDK and CLI support operations such as uploading, listing, copying, and deleting objects. A delete action should also update the corresponding database record, or use an intentional deletion queue/retry strategy so the two systems do not drift. Deleting a file from the database does not automatically guarantee the blob was removed. Conversely, a blob may remain after a failed database write.

Check current Blob usage and billing. Vercel documentation notes that writes, copies, and listings count as advanced operations; dashboard browsing can also call list APIs and affect operation usage. Delete operations have different billing treatment than writes, but remain subject to rate limits. Repeatedly listing the entire store on every page request is inefficient; use your database for application indexes and list Blob only for management or reconciliation tasks.

## Common mistakes and troubleshooting

- **Function request fails on a large upload:** Use direct client uploads for files exceeding the function request-body limit.
- **Secret token appears in browser source:** Move the SDK call to the server or use the official client-upload token exchange. Rotate an exposed token.
- **A private file is accessible to anyone:** Confirm the store mode and SDK access option; do not rely on URL secrecy. Check that every download performs authorization.
- **Uploads overwrite another user's file:** Use server-generated paths and randomized suffixes or unique object IDs.
- **Blob exists but the app cannot find it:** The database metadata step may have failed. Use retries or a reconciliation job for orphaned objects.
- **Storage usage rises unexpectedly:** Inspect upload size/type rules, client token authorization, frequent list calls, retries, and dashboard operations.
- **Image files display incorrectly:** Set or verify content type and inspect the actual file bytes; a `.jpg` filename alone does not make content a JPEG.

## Exercises (with answers)

1. **An app stores private invoices. Should it use a public Blob store because the URLs are hard to guess?**
   **Answer:** No. Hard-to-guess URLs are not access control. Use private storage and authenticate and authorize each download.

2. **A video upload is too large for a function request. What upload architecture should you use?**
   **Answer:** Use a server-authorized client upload so the browser uploads directly to Blob. Limit file size, type, path, and user permissions when issuing the token.

3. **What belongs in the database when a profile picture is stored in Blob?**
   **Answer:** Store the owner, safe display filename, object pathname or URL, MIME type, size, and timestamps. Store the image bytes in Blob.

4. **Why is checking `file.type === "image/png"` alone not enough for a security-sensitive upload?**
   **Answer:** The browser controls that metadata and can lie. Validate size and inspect the actual content/signature; use additional scanning or decoding for the application's risk level.

5. **The Blob upload succeeds, but inserting its URL into the database fails. How can the system recover?**
   **Answer:** Retry the metadata write safely, or track the upload as pending and reconcile it. If it cannot be used, delete the orphaned object through a cleanup process.

## Challenge: build a safe document upload flow

Design an upload flow for signed-in users to store private PDF receipts. Include authorization, a maximum file size, safe object names, metadata records, download checks, and cleanup if the database write fails. Include tests for a user uploading a non-PDF, an oversized file, and one user attempting to download another user's receipt.

### One possible solution

1. Create a private Blob store and connect it only to the environments that need it.
2. Authenticate the request and verify the user may upload a receipt for the specified order.
3. Enforce a conservative size limit and verify the file signature is a PDF; do not trust the extension alone.
4. Generate `receipts/{server-generated-user-id}/{random-id}.pdf`; do not use a client-supplied pathname.
5. Upload using the documented private Blob SDK API, then insert a database record for owner, order, pathname, size, content type, and timestamp.
6. If metadata persistence fails, retry idempotently or enqueue a cleanup operation for the uploaded object.
7. On download, fetch the record by ID, verify the authenticated user's access to its order, and only then retrieve/stream the private object.
8. Test valid upload/download, non-PDF rejection, oversized upload rejection, cross-user access returning 403 or 404, and cleanup after a simulated database error.

## Key takeaways

- Blob is object storage for file bytes; keep application records and permissions in a database.
- Public URLs are accessible to anyone who has them. Private files require server-side authorization.
- Use server uploads for small files and an authorized direct client-upload flow for larger files.
- Validate actual content, size, user ownership, and path; never expose storage credentials.
- Plan for partial failures, cleanup, operation usage, and storage costs.

## Official references

- [Vercel: Blob](https://vercel.com/docs/vercel-blob)
- [Vercel: Server uploads](https://vercel.com/docs/vercel-blob/server-upload)
- [Vercel: Client uploads](https://vercel.com/docs/vercel-blob/client-upload)
- [Vercel: Private Blob storage](https://vercel.com/docs/vercel-blob/private-storage)
- [Vercel: Blob security](https://vercel.com/docs/vercel-blob/security)
- [Vercel: Blob SDK](https://vercel.com/docs/vercel-blob/using-blob-sdk)
- [Vercel CLI: Blob commands](https://vercel.com/docs/cli/blob)
