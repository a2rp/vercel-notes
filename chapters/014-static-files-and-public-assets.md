# Chapter 014: Static Files and Public Assets

## What you will learn

Static files are files served to a visitor without creating a new response from application logic for each request. Common examples include images, fonts, icons, downloadable PDFs, compiled CSS, and JavaScript bundles. This chapter explains where assets live, how their URLs map to files, and why “public” really means publicly reachable.

## Static asset basics

A static asset is delivered as a file. The browser requests a URL such as `/logo.svg`, and the hosting platform returns the corresponding asset. Static assets are commonly cached through a content delivery network (CDN), which can reduce latency for visitors around the world.

Many Vercel framework adapters use a project `public/` directory for files that should be available from the deployment root. A simplified example is:

```text
my-app/
├── public/
│   ├── favicon.ico
│   └── images/
│       └── logo.svg
└── src/
```

In frameworks that follow this convention, the URLs are typically `/favicon.ico` and `/images/logo.svg`. Verify the exact behavior for your framework. Some assets should instead be imported from source code so the bundler can fingerprint, transform, or optimize them.

If you use Vercel's Build Output API directly, its specification has a dedicated static output area. Framework users usually do not need to manually create that structure; their framework adapter produces the deployment output.

## Public directory versus imported asset

A public asset is addressed by a stable path that you choose, such as `/robots.txt`. It is useful for files that must keep a specific URL or be referenced by external tools. An imported asset is referenced by application code and may be processed by the framework build tool, which can add a content hash or transform the file.

Use public files for things such as:

- `robots.txt`, `favicon.ico`, or a well-known verification file;
- images with a stable URL used by an external system;
- a downloadable document intended for every visitor;
- files that the framework docs specifically say belong in `public/`.

Use imported assets when you want the bundler to track usage, optimize, fingerprint, or include a file in a component's dependency graph. The right choice depends on the framework and how the asset is used.

## A file in `public/` is not private

Files placed in a public asset directory are intended to be served to visitors. Do not place API keys, private customer exports, internal documents, database backups, or credentials there. A hard-to-guess file name is not an access-control system.

If a document should be available only to signed-in users, store it in a protected data or object-storage system and authorize each request through server-side logic. Do not rely on hiding a public URL.

## File paths and casing

Use paths that match the generated URL and the file name exactly. Production hosting commonly treats paths as case-sensitive even when a developer's local machine does not. If the file is `Logo.svg`, linking to `/logo.svg` may fail after deployment on a case-sensitive system.

Be careful with leading slashes and relative paths:

- `/images/logo.svg` means a path from the site's root.
- `images/logo.svg` may be relative to the current page URL, depending on HTML and framework behavior.

For a site hosted under a base path or custom routing setup, check framework settings and use the framework's asset helper when available.

## Caching and file names

Static content is often cached so repeat requests are fast. Build tools may attach content hashes to imported assets so a changed file gets a new URL. A stable public URL, such as `/logo.svg`, may need cache behavior that allows users to receive updated content after a change. Vercel and frameworks apply defaults, and you can configure response headers when needed; see the caching chapter before adding custom cache rules.

For frequently updated files, consider versioned names or framework-generated hashes. For files that rarely change, long-lived caching can be effective, but only when the URL changes whenever the content changes. Never assume cache behavior without checking the response headers and framework documentation.

## Example: add a favicon and downloadable guide

Place `favicon.ico` and `getting-started.pdf` in the framework's public asset directory. In a conventional framework, the deployment may expose them at `/favicon.ico` and `/getting-started.pdf`. Open both URLs in a preview deployment. Confirm the files are intended for everyone, their MIME types are correct, and no sensitive data is inside the PDF.

## Example: image import in a component

A framework may allow importing an image from the source tree:

```jsx
import productImage from "./product-image.png";

export function ProductPhoto() {
  return <img src={productImage} alt="A blue ceramic mug" />;
}
```

This is illustrative; image import and optimization support differ across frameworks. Use the framework's documented image component or asset convention when available, and provide useful alternative text for meaningful images.

## Common mistakes

- **Putting secrets in `public/`:** Anyone who can reach the URL can fetch the file.
- **Using the wrong path:** The URL may need to start at `/` or match a framework's helper.
- **Case mismatch:** `Logo.png` and `logo.png` are different names on case-sensitive hosting.
- **Editing a generated output folder:** Build output is often recreated; change the source asset instead.
- **Assuming every asset should be public:** Private downloads need authenticated access, not a public file path.
- **Caching mutable content forever:** Use versioned URLs or appropriate cache headers for files that change.

## Exercises (with answers)

### Exercise 1: Map the URL

A framework serves `public/images/team.jpg` from the site root. What URL would commonly request it?

**Answer:** `/images/team.jpg`, subject to the framework's documented public-directory convention.

### Exercise 2: Public or private?

Should you place a database export in `public/` if its filename is difficult to guess?

**Answer:** No. A public asset is intended to be fetchable. Store private files behind authenticated server-side authorization or a protected storage service.

### Exercise 3: Diagnose case sensitivity

The file is named `Logo.svg`, but the page requests `/logo.svg`. Why might it work locally but fail after deployment?

**Answer:** The local filesystem may be case-insensitive, while production path resolution can be case-sensitive. Match the URL's casing to the actual file name.

### Exercise 4: Choose the asset type

You need a stable `/robots.txt` URL for crawlers. Is a public static file a reasonable choice?

**Answer:** Yes, if its contents are intended to be public. Put it in the framework's documented public asset location and verify the deployed URL.

## Challenge: publish assets safely

A marketing page needs a public logo, an account-only invoice PDF, and a favicon. Describe where each should go.

**One possible answer:** Put the logo and favicon in the framework's public asset directory or import the logo through the framework's asset pipeline as appropriate. Store the invoice in protected object storage or another private system; serve it only after server-side authentication and authorization. Test the public assets in a preview and verify an unauthenticated visitor cannot retrieve the invoice.

## Key takeaways

- Static assets are files served directly and can benefit from CDN delivery.
- Frameworks commonly expose a `public/` directory at the deployment root; verify the framework convention.
- Public means accessible to visitors, so never place secrets or private documents there.
- Check paths and filename casing against the actual deployed output.
- Use intentional caching and stable or versioned asset URLs according to how often the file changes.

## Official references

- [Static files in the Vercel Build Output API](https://vercel.com/docs/build-output-api/primitives)
- [Frameworks on Vercel](https://vercel.com/docs/frameworks)
- [Configuring build output](https://vercel.com/docs/builds/configure-a-build)
- [Static assets for Express](https://vercel.com/docs/frameworks/backend/express)
- [Vercel caching concepts](https://vercel.com/docs/caching)
