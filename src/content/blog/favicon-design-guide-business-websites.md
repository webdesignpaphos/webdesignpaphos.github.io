---
title: "Favicon Design: The Small Icon That Makes Your Website Look Professional"
description: "A practical guide to designing and shipping a favicon that stays sharp on every browser, phone and dark theme, with the exact files and code you need."
author: "Web Design Paphos"
date: "2026-12-27"
category: "Web Design"
readTime: "8 min read"
---

The favicon is the smallest piece of design on your website, and one of the most neglected. It sits in the browser tab, in bookmarks, in history lists, in search results on mobile and on the home screen of anyone who saves your site to their phone. When it is missing, blurry or invisible against a dark browser theme, it quietly tells visitors that nobody finished the details.

For a local business, the favicon matters more than you might expect. People who research a restaurant, a villa rental or a dentist rarely visit one site. They open six tabs and compare. A clear, recognisable icon is how they find your tab again among the others.

This guide explains how to design a favicon that works at 16 pixels, which files you actually need in 2026, and how to make the icon adapt to light and dark browser themes.

## Why the Favicon Deserves Real Design Time

### It is a navigation aid, not decoration

When a visitor has many tabs open, the page title is often cut off. The favicon is the only thing left to identify your site. A default grey globe or a generic hosting-company logo makes your tab impossible to spot. A distinctive shape and colour lets people jump straight back to you.

### It builds trust at a glance

A missing favicon is one of the small signals that make a site feel unfinished or even untrustworthy. It will not cost you a sale on its own, but combined with a slow page or a broken layout it adds up. A crisp icon, consistent with your logo and brand colours, supports the polished impression your other design decisions are working to create.

### It travels further than you think

Beyond the tab, your icon appears in:

- Bookmarks and browser favourites
- Browser history and the "most visited" tiles
- Mobile browser tab switchers
- Home screen shortcuts on iOS and Android
- Some search result listings on mobile

Each of these places uses a different size, which is why one file is no longer enough.

## Designing for 16 Pixels

The biggest mistake is shrinking the full logo until it becomes an unreadable smudge. A favicon is not a small logo. It is a separate, simplified mark.

### Use one shape or one letter

The best favicons are built from a single idea: an initial, a symbol, or a simple geometric shape. If your logo is a wordmark such as "Cyprus Coastal Villas", use the first letter or the symbol on its own. Test it by viewing the design at actual size, not zoomed in. If you cannot tell what it is at 16 by 16 pixels, simplify further.

### Keep contrast high

Thin lines, gradients and subtle shadows disappear at small sizes. Use bold shapes and strong colour contrast between the mark and its background. Aim for at least the same contrast ratio you would apply to text, ideally 4.5:1 or better.

### Choose a background deliberately

You have two main options:

- **Transparent background:** The mark floats on the browser chrome. This looks clean but can vanish on dark tabs if your mark is dark.
- **Solid background shape:** A coloured square or circle behind the mark guarantees contrast in every theme. For most small businesses this is the safest choice.

### Respect your brand colours

Use your primary brand colour as the background or the mark. Consistency matters more than cleverness here. If your site uses a deep blue and warm orange, the favicon should too.

## The Files You Actually Need

Older guides list a dozen icon sizes from 57 to 152 pixels. Browsers have moved on, and a short set now covers almost every situation. Most current guides converge on this list:

1. **favicon.svg:** A scalable vector icon for modern browsers. It stays sharp on any screen density and can be only a kilobyte or two.
2. **favicon.ico:** A fallback for older browsers and tools that still request /favicon.ico automatically. Include 32 by 32 pixels at minimum, and many designers pack 16, 32 and 48 into the one file.
3. **apple-touch-icon.png:** A 180 by 180 pixel PNG used when someone adds your site to their iPhone or iPad home screen. iOS does not use the SVG here.
4. **icon-192.png and icon-512.png:** PNG icons referenced by the web manifest for Android and installable web apps.
5. **manifest.webmanifest:** A small JSON file that tells Android which icons to use.

### The HTML to add

Place these lines inside the head of every page:

```html
<link rel="icon" href="/favicon.ico" sizes="48x48">
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
<link rel="manifest" href="/manifest.webmanifest">
```

The `sizes="48x48"` attribute on the ICO link is deliberate. Without it, some browsers pick the ICO over the SVG and you lose the sharp vector version and its dark mode behaviour.

### The manifest

```json
{
  "name": "Your Business Name",
  "icons": [
    { "src": "/icon-192.png", "type": "image/png", "sizes": "192x192" },
    { "src": "/icon-512.png", "type": "image/png", "sizes": "512x512" },
    { "src": "/icon-512-maskable.png", "type": "image/png", "sizes": "512x512", "purpose": "maskable" }
  ]
}
```

## Apple Touch Icon Rules

The home screen icon has its own quirks:

- **Use a fully opaque background.** Transparent areas can render as black, which looks like a mistake.
- **Do not add rounded corners yourself.** iOS applies its own corner mask. Supply a plain square.
- **Leave breathing room.** Keep the mark inside roughly 80 percent of the canvas so nothing is clipped, with around 20 pixels of padding at 180 pixels.

## Maskable Icons for Android

Android may crop your icon into a circle, a squircle or a rounded square depending on the phone manufacturer. A maskable icon includes extra padding, called a safe zone, so the important part of the mark stays visible after cropping. Keep your symbol within the central 60 to 70 percent of the canvas and fill the rest with your background colour. You can preview the result with the free Maskable.app tool.

## Making the Favicon Adapt to Dark Mode

Many of your visitors use a dark browser theme. A dark navy mark on a transparent background becomes nearly invisible there. SVG solves this because it can contain CSS, including a media query for colour scheme:

```html
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32">
  <style>
    .mark { fill: #1b3a5c; }
    @media (prefers-color-scheme: dark) {
      .mark { fill: #f2f6fa; }
    }
  </style>
  <circle class="mark" cx="16" cy="16" r="12"/>
</svg>
```

The icon now switches automatically between a dark mark on light tabs and a light mark on dark tabs. This is the technique described in web.dev's guide to adaptive favicons, and it works in Chrome and Firefox. Safari support has historically been more limited, which is another reason to prefer a solid background shape if your audience uses many Apple devices.

If you would rather avoid the complexity, a solid coloured background behind your mark works in every theme with no extra code.

## Tools That Save Time

You do not need to export each file by hand:

- **RealFaviconGenerator:** Upload one image and it produces every file plus the HTML, with previews for different platforms.
- **Figma or Illustrator:** Design the mark on a 32 by 32 pixel artboard so you judge it at true size.
- **SVGOMG:** Compress the SVG and strip metadata. A good favicon SVG is often under 1 KB.
- **Maskable.app:** Test the Android safe zone.
- **Astro favicon packages:** If your site runs on Astro, community packages can generate the full set during the build.

## Common Mistakes to Avoid

- **Using the full logo.** It becomes unreadable. Create a simplified mark.
- **Only providing a 16 pixel PNG.** It looks soft on high density screens. Prefer SVG.
- **Forgetting the cache.** Browsers cache favicons aggressively. After changing yours, add a version string such as `/favicon.svg?v=2` and hard refresh to check.
- **Transparent Apple touch icon.** It can show up with a black background.
- **Never testing on a phone.** Add your own site to your home screen and see what a customer sees.
- **Missing favicon on subpages.** The link tags belong in your shared layout so every page includes them.

## A Quick Checklist

Before you consider the job done:

1. The mark is recognisable at 16 by 16 pixels.
2. You have an SVG, an ICO, a 180 pixel Apple icon and manifest icons.
3. The head of every page links to them correctly.
4. The icon is visible on both light and dark browser themes.
5. You tested on desktop Chrome, Safari, Firefox and a real phone.
6. Colours match your brand palette.

## Final Thoughts

A favicon takes an hour or two to do properly and then works for years. It helps people find your tab, reinforces your brand in the places they see it every day, and signals that the details of your site have been looked after. For a business competing for attention in a crowded browser, that is a very good return on a very small icon.

[Web Design Paphos](https://webdesignpaphos.github.io/) helps businesses in Cyprus build fast, modern websites.
