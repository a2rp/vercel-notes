# Chapter 026: Image Optimization

## What you will learn

Images often account for more bytes than the rest of a page. This chapter explains how image optimization reduces transfer size and adapts dimensions to the visitor's screen. You will use a framework image component, configure a safe remote-image allowlist, choose meaningful alternatives, understand caching and usage, and debug common failures. Vercel supports image optimization through integrations for frameworks such as Next.js, Nuxt, SvelteKit, and Astro; exact setup depends on the framework.

## Why images need attention

A 4000-pixel-wide photograph may look no better than a 700-pixel image inside a small card, but it takes longer to download. A large image can delay the page's most visible content and consume mobile data. Optimizing images can resize them, encode them in a format supported by the browser, and cache transformed results for later requests.

Optimization is not simply “make every file as small as possible.” A low-quality hero image looks visibly damaged; a thumbnail may not benefit from another transformation; and a decorative image may not need to be loaded at all. Choose source dimensions, quality, responsive behavior, and alternative text based on the image's purpose.

## Use your framework's image component

In Next.js, `next/image` adds image-specific behavior to the normal HTML image element. A local image can be imported so the build knows its dimensions:

```tsx
import Image from "next/image";
import portrait from "./portrait.jpg";

export function ProfileCard() {
  return (
    <figure>
      <Image
        src={portrait}
        alt="Mina, the course instructor, smiling outdoors"
        sizes="(max-width: 640px) 100vw, 320px"
        style={{ width: "100%", height: "auto" }}
      />
      <figcaption>Mina, course instructor</figcaption>
    </figure>
  );
}
```

`alt` should communicate the image's meaning to someone who cannot see it. If the image is purely decorative and adds no information, use an empty `alt=""`. Avoid filenames as alt text and do not repeat a nearby caption word for word unless it adds needed context.

The `sizes` attribute tells the browser how wide the image will appear at different viewport widths. When an image fills a mobile screen but occupies only one third of a desktop layout, a rule such as `sizes="(max-width: 640px) 100vw, 33vw"` helps the browser select an appropriately sized candidate. The CSS layout and `sizes` should agree: a false size hint can make the browser download an image that is too large or blurry.

For a plain HTML image, provide intrinsic dimensions to reserve space and reduce layout shifts:

```html
<img src="/images/mountain.webp" width="1200" height="800"
     alt="Snow-covered mountains at sunrise" loading="lazy">
```

The intrinsic width and height establish the aspect ratio; CSS controls the displayed size. Lazy-load images below the initial viewport. The main hero image that is immediately visible may need eager loading or high fetch priority, but do not preload every image. In current Next.js versions, the `preload` prop exists for cases where preloading the likely Largest Contentful Paint image is appropriate; framework versions differ, so confirm the installed version's API.

## Allow remote image sources narrowly

For security, Next.js does not optimize arbitrary remote URLs by default. Add only the hosts and path patterns your application uses in `next.config.ts`:

```ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  images: {
    remotePatterns: [
      {
        protocol: "https",
        hostname: "images.example.com",
        port: "",
        pathname: "/catalog/**",
      },
    ],
  },
};

export default nextConfig;
```

This permits HTTPS images under `/catalog/` from one host. A source such as `https://images.example.com/avatars/person.jpg` will not match that path. Be as specific as practical. A broad wildcard permits more remote sources than the application needs. Do not accept an arbitrary user-provided URL and pass it directly to an image optimizer.

Remote files are not available to the build process, so the component usually needs dimensions or a layout strategy that preserves its aspect ratio:

```tsx
<Image
  src="https://images.example.com/catalog/camera.jpg"
  alt="Black mirrorless camera viewed from the front"
  width={1200}
  height={900}
  sizes="(max-width: 700px) 100vw, 50vw"
/>
```

The optimizer fetches the source without forwarding the visitor's authentication headers. If the image source requires user authentication, use a suitable public signed URL or an intentional unoptimized/authenticated delivery design. Never assume the optimization service can use the browser's private cookies to retrieve the original.

## What Vercel does with an optimized request

When a supported framework requests an optimized image, Vercel validates the request and its source configuration. For a cache miss, the platform fetches the source, transforms it to a requested size and format, stores the result, and returns it. Later requests can use a cached transformed image. The exact cache lifecycle, limits, and metered usage depend on current Vercel behavior and plan; check the image optimization documentation and your usage dashboard.

Image URLs are derived from source, requested width, quality, and format. Too many arbitrary widths or quality values can create many distinct transformations. In Next.js, configure an intentional set of allowed `deviceSizes`, `imageSizes`, `qualities`, and formats when appropriate; do not add a custom allowlist without understanding the version's defaults. A build-time static import can also provide dimensions and fingerprinted asset behavior.

Optimization is not beneficial for every file. Tiny icons, vector graphics, and animated GIFs often should be served as-is, because transformation may add work or change the format's behavior. The component's `unoptimized` option can bypass the image optimizer for a specific case. Use it selectively; disabling optimization globally may increase transfer size for large photographs.

## Layout patterns

For a card image with a fixed aspect ratio, use a container and `fill`:

```tsx
<div className="thumbnail">
  <Image
    src={product.imageUrl}
    alt={product.imageAlt}
    fill
    sizes="(max-width: 700px) 100vw, 25vw"
    style={{ objectFit: "cover" }}
  />
</div>
```

```css
.thumbnail {
  position: relative;
  aspect-ratio: 4 / 3;
  overflow: hidden;
}
```

The parent must establish positioning and dimensions so the absolutely positioned image has a box. `object-fit: cover` fills the box and crops excess; `contain` shows the entire image and may leave empty space. Choose based on whether the crop could remove important content.

## Accessibility and content quality

Write alternative text for the job the image performs. “Red bicycle leaning against a brick wall” is more useful than “photo.” A product image might need the product name and distinguishing color; an image that repeats a heading can be decorative. If a chart conveys data, provide the key information in surrounding text or a data table because alt text alone may not be sufficient for a complex graphic.

Do not rely on a blurred placeholder or image-only text to communicate important information. Ensure contrast and page layout still work while the image loads or fails. Serve a sensible fallback when a CMS image is missing.

## Common mistakes and troubleshooting

- **“Invalid image URL” or remote host error:** Confirm protocol, hostname, port, path, and any query-string constraints match `remotePatterns` exactly. Restart the dev server after changing Next.js configuration.
- **Image is blurry:** Check the source resolution, `sizes`, CSS display width, and allowed widths. A browser cannot recover details absent from the original.
- **Image downloads too much data:** Use responsive `sizes`, appropriate source dimensions, lazy loading below the fold, and reasonable quality.
- **Layout jumps when the image appears:** Supply width and height or reserve a correctly proportioned box with CSS `aspect-ratio`.
- **Private source returns an error:** The image optimizer does not forward user auth headers. Choose a delivery design that does not depend on those headers.
- **Transformation usage grows unexpectedly:** Look for arbitrary image widths, quality values, rotating source URLs, and repeated cache misses. Restrict allowed patterns and dimensions, and inspect current usage metrics.
- **SVG or animation changes unexpectedly:** Serve formats that need their original behavior without optimization, and follow the framework's security guidance for SVG.

## Exercises (with answers)

1. **A desktop product grid shows four columns; on mobile it shows one. What `sizes` hint could reflect this?**
   **Answer:** For example, `sizes="(max-width: 700px) 100vw, 25vw"`, assuming the mobile image fills the viewport and each desktop image uses roughly one quarter of the viewport. Adjust for gutters and the actual layout.

2. **Why should a remote pattern specify a pathname instead of allowing every path on a large host?**
   **Answer:** A narrow allowlist limits which remote images can be fetched and optimized, reducing unwanted sources and abuse surface.

3. **A decorative background illustration sits beside a heading that already says the same thing. What alt text is appropriate?**
   **Answer:** If it adds no information, use empty alternative text (`alt=""`) or render it decoratively so assistive technology can skip it.

4. **Why can a 20 KB icon be a poor candidate for dynamic optimization?**
   **Answer:** It is already small; an extra transformation may not reduce transfer size enough to justify processing and cache usage. Serve SVG or the compact asset directly when appropriate.

5. **Your card image suddenly has a 400-pixel gap where it should be. What should you inspect when using `fill`?**
   **Answer:** Check that the parent is positioned and has an explicit size or aspect ratio, and inspect the image's `object-fit` behavior.

## Challenge: build a responsive product gallery

Create a gallery for a product page with one large hero image and four thumbnails. The image source may be local or from a trusted CDN. Define the narrowest reasonable remote allowlist, reserve image space, send accurate alt text, load below-the-fold thumbnails lazily, and prioritize only the hero when it is the page's main visible content. Test it at a small mobile width and a large desktop width.

### One possible solution

1. Configure a remote pattern for `https://images.example.com/catalog/**` only, or use local static imports.
2. Store image metadata with each product: source URL, intrinsic width, intrinsic height, and meaningful alt text. Mark decorative images with an empty alt string.
3. Render the hero with its true aspect ratio, responsive `sizes`, and a high fetch priority only if it is actually the likely LCP image. Use current framework guidance for preload behavior.
4. Render thumbnails in fixed aspect-ratio containers. Use `loading="lazy"` or framework-equivalent lazy behavior for off-screen images.
5. Avoid generating arbitrary widths; use the framework's configured device and image sizes.
6. Test the remote allowlist with one allowed URL and one blocked URL, and inspect network transfer size, layout shift, alt text, and image quality at both viewport sizes.

## Key takeaways

- Responsive sizing, source quality, and loading priority matter as much as the optimizer.
- Configure remote images with a specific host and path allowlist.
- Provide meaningful alt text and reserve layout space before images load.
- Optimize large photos; bypass optimization for assets that do not benefit, such as tiny icons or animations.
- Monitor image transformations and cache usage, and confirm current platform limits in official documentation.

## Official references

- [Vercel: Image Optimization](https://vercel.com/docs/image-optimization)
- [Vercel: Image Optimization quickstart](https://vercel.com/docs/image-optimization/quickstart)
- [Vercel: Managing image optimization costs](https://vercel.com/docs/image-optimization/managing-image-optimization-costs)
- [Next.js: Image component](https://nextjs.org/docs/app/api-reference/components/image)
- [Next.js: `next.config.js` image configuration](https://nextjs.org/docs/app/api-reference/config/next-config-js/images)
