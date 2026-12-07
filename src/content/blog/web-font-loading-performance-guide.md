---
title: "Web Font Loading Performance: How to Stop Fonts Slowing Down Your Website"
description: "Fonts are one of the most overlooked causes of slow websites. Learn how font-display, preloading, and subsetting can fix LCP and CLS in one afternoon."
author: "Web Design Paphos"
date: "2026-12-07"
category: "Web Design"
readTime: "9 min read"
---

You run a PageSpeed Insights test on your website, and the score comes back lower than expected. You look at the recommendations and see "eliminate render-blocking resources" or "ensure text remains visible during webfont load." These are font problems, and they are more common than most website owners realise.

Web fonts are one of the most frequently overlooked causes of slow page loads and poor Core Web Vitals scores. The average website loads somewhere between three and six font files, and each one arrives with a cost: a delayed render, an invisible text flash, or a jarring layout shift when the page snaps from a system font to your chosen typeface.

This guide explains exactly how font loading works, why it goes wrong, and what you can do about it. The fixes are practical, well-supported across all major browsers, and many can be applied in a single afternoon.

## Why Fonts Hurt Website Performance

When a browser loads a web page, it works through a sequence: HTML is parsed, CSS is downloaded and parsed, and only then does the browser know which fonts it needs. By the time it discovers a custom font inside a `@font-face` rule buried in your stylesheet, the page is already well into its loading process.

The browser now has two options while it waits for the font file to arrive. It can render the text invisibly, holding back content until the font lands. Or it can show text in a fallback system font and swap in the custom font when it arrives. Neither option is ideal, but each failure mode has a different name.

### FOIT: Flash of Invisible Text

FOIT stands for Flash of Invisible Text. The browser decides to hold text until the font file is ready, which means visitors see blank space where words should appear. For a site focused on conversion, this is damaging. If the most important headline on your page is invisible for the first two seconds of loading, visitors may leave before they can read it.

FOIT is also directly measured by Google's Largest Contentful Paint (LCP) metric. If your hero headline is a web font, and it cannot render until the font file has arrived, your LCP will be slow regardless of how fast everything else loads.

### FOUT: Flash of Unstyled Text

FOUT stands for Flash of Unstyled Text. Here the browser shows text in a system fallback font immediately, then swaps in the custom font once it has loaded. This is better than FOIT from an accessibility and usability standpoint since content is readable right away. The drawback is that the swap can cause a visible layout jump if the system font and the custom font take up different amounts of space on the page.

That layout jump is measured by Google's Cumulative Layout Shift (CLS) metric, which penalises unexpected movement of page content. A bad font swap can push your CLS score into the red even if every other aspect of your page is well-optimised.

## The font-display Property: One Line That Changes Everything

The `font-display` property is added inside a `@font-face` rule and controls how the browser handles that font while it loads. It is the single most impactful font performance setting you can apply, and it is supported across every modern browser.

```css
@font-face {
  font-family: 'Inter';
  src: url('/fonts/inter.woff2') format('woff2');
  font-weight: 400;
  font-display: swap;
}
```

There are five possible values, each producing different behaviour:

### font-display: auto

This is the browser default if you do not specify anything. Each browser decides its own behaviour, which usually means a short invisible period followed by a swap. Because the behaviour is inconsistent across browsers, this is the value you want to avoid.

### font-display: block

Block forces a short invisible period (around three seconds in most browsers) while it waits for the font. After that window, it swaps in the fallback. This is the right choice for icon fonts where the character itself carries meaning, since showing the wrong glyph from a system font is worse than showing nothing briefly. For body text and headings, however, block is the wrong choice and directly harms LCP.

### font-display: swap

Swap shows the fallback font immediately with zero delay, then swaps in the custom font whenever it arrives. This is the most commonly recommended value because text is never invisible. The tradeoff is that the swap can happen late in the load process (even after several seconds if the font server is slow), and that late swap will cause a layout shift. Using `swap` together with fallback font metric adjustments (explained below) gives you the best of both worlds.

### font-display: fallback

Fallback is a middle path. The browser holds text invisible for a very short period (around 100 milliseconds), then shows the system fallback. If the custom font has not arrived within about three seconds, the browser gives up and uses the fallback for the rest of the page session. This reduces late swaps compared to `swap` while still showing text almost immediately. It is a reasonable choice for heading fonts where you can tolerate a brief invisible flash.

### font-display: optional

Optional gives the browser a 100-millisecond window to load the font. If it does not arrive in time, the browser uses the system fallback for the entire page load and does not swap at all. On the next visit, the font will likely be cached and display immediately. This is the best choice for performance because it completely eliminates late layout shifts, though it means first-time visitors may see the system font rather than your brand typeface.

## Preloading Critical Fonts

Even the best `font-display` setting cannot help if the font file starts downloading too late. By default, browsers do not discover `@font-face` rules until they have finished downloading and parsing your stylesheet, which often means the font request starts several hundred milliseconds into the loading process.

Preloading tells the browser about your font file early, in the HTML head, so the download begins before the CSS is even parsed:

```html
<link
  rel="preload"
  href="/fonts/inter-400.woff2"
  as="font"
  type="font/woff2"
  crossorigin
>
```

Three details matter here. First, the `crossorigin` attribute must be present, even if the font is hosted on your own domain. Without it, the browser will silently ignore the preload and download the font twice. Second, use the exact path and filename of your WOFF2 file. Third, limit preloads to one or two of the most critical fonts, typically the regular weight of your body typeface and your primary heading font. Preloading every font file will not help and may hurt, because preloaded resources compete with other critical resources for bandwidth.

A good rule: preload the font file for any text that appears above the fold. If your hero section uses a custom heading font, preload that specific file. Leave the rest to load normally.

## Use WOFF2 and Drop Everything Else

WOFF2 is the optimal font format in 2026. It offers around 30 percent better compression than WOFF, and it is fully supported by every browser in use today. If your website is still serving TTF, EOT, or even WOFF as the primary format, switching to WOFF2 alone can reduce your font payload by a third.

A well-structured `@font-face` declaration now only needs one format entry:

```css
@font-face {
  font-family: 'Inter';
  src: url('/fonts/inter-400.woff2') format('woff2');
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}
```

The old patterns with four different format declarations (eot, woff, ttf, svg) served browsers from 2010 to 2015. That browser share is now effectively zero. Removing those legacy format entries simplifies your CSS and removes ambiguity about which file the browser will choose.

## Reducing Font File Size with Subsetting

A full typeface file contains glyphs for every character the font supports: Latin, Latin Extended, Cyrillic, Greek, Vietnamese, Arabic, and more. If your website is in English, Greek, or another single-language context, you are loading glyphs you will never use.

Subsetting removes unused character ranges from the font file and can reduce file size by 50 to 80 percent. A typical Inter Regular WOFF2 file is around 100 kilobytes. A subset containing only Basic Latin, Latin Extended-A, and common punctuation might weigh 20 to 30 kilobytes.

There are several tools for subsetting:

**FontSquirrel Webfont Generator** is a browser-based tool that accepts any font file and produces a subset WOFF2. You choose which character ranges to include and download the result. It is the simplest option for a one-time setup.

**Glyphhanger** is a command-line tool that can analyse your actual website content and produce a subset containing only the characters you actually use. This produces the smallest possible font files but requires a Node.js environment.

**Google Fonts** automatically subsets fonts by language. If you are loading from Google Fonts, you can append `&subset=latin` or `&subset=greek` to your request URL to limit what is served.

For a website serving businesses in Cyprus, a subset that includes Basic Latin, Latin Extended (for characters like accented letters in borrowed words), and Greek characters covers every real-world need while keeping file sizes minimal.

## Self-Hosting Versus Google Fonts

For years, loading fonts from Google Fonts was considered a reasonable performance tradeoff because browsers cached font files from Google's CDN across different websites. If a visitor had already visited another site using the same Google Font, the font file was already on their device.

That benefit was removed in Chrome 86 (2020) and has since been removed in Safari and Firefox as well. Cross-site caching is blocked for privacy reasons. Every visitor now downloads your font from Google's CDN on their first visit to your site, regardless of which other sites they have visited.

This changes the calculation. Self-hosting your fonts now offers clear advantages: no additional DNS lookup for fonts.googleapis.com or fonts.gstatic.com, full control over caching headers (you can set long-lived cache headers for fonts since they rarely change), and no risk of a third-party CDN outage or Terms of Service change affecting your site.

Google Fonts makes self-hosting straightforward. The download link on any font page provides WOFF2 files ready to host on your own server. Tools like google-webfonts-helper (a web tool at gwfh.mranftl.com) generate the CSS and provide the files in one step.

## Eliminating Layout Shift with Fallback Font Metrics

If you are using `font-display: swap` and your website still scores poorly on CLS, the font swap itself is likely the culprit. The solution is to adjust the metrics of your fallback system font so that it takes up almost the same space as your custom font. When the custom font arrives and swaps in, the layout barely moves because the two fonts are already sized very similarly.

This is done with four CSS properties applied to a fallback `@font-face` declaration:

```css
@font-face {
  font-family: 'Inter Fallback';
  src: local('Arial');
  ascent-override: 90%;
  descent-override: 22%;
  line-gap-override: 0%;
  size-adjust: 107%;
}

body {
  font-family: 'Inter', 'Inter Fallback', sans-serif;
}
```

The exact values depend on the difference between your custom font and the system font you are using as a fallback. The easiest way to find them is to use a tool designed for this purpose. **fontpie** is a command-line tool that calculates the override values for you. If you are using a modern framework like Astro, Next.js, or Nuxt.js, font metric adjustment is built into the font loading utilities and happens automatically.

## Running a Font Audit on Your Own Website

If you have never audited your website's font loading, here is a practical process to follow:

**Step 1: Open Chrome DevTools and go to the Network tab.** Filter by "Font" to see every font file your page loads. Note the number of files, their sizes, and when they start downloading relative to the page load start. Font files that begin loading late (after 1 second from page start) are good candidates for preloading.

**Step 2: Run PageSpeed Insights** on your homepage and check for these specific audit items in the report: "Eliminate render-blocking resources" (look for font CSS files in the list), "Ensure text remains visible during webfont load" (this confirms you need font-display), and fonts appearing in the LCP critical path trace.

**Step 3: Check your font-display values.** If you are using Google Fonts via a stylesheet link, the fonts will use `swap` by default. If you are using custom-hosted fonts or an older Google Fonts URL format, check whether `font-display` is set at all.

**Step 4: Count your font weight files.** Each combination of typeface and weight (Regular 400, Medium 500, Bold 700) is a separate network request. If you are loading five or more individual font files, consider whether all those weights are truly necessary or whether a variable font might reduce the total to one or two files.

**Step 5: Check your font file format.** If your hosting provider or theme includes TTF or WOFF files, convert them to WOFF2 using an online converter or the pyftsubset tool. The file size reduction alone is worth the effort.

## A Font Loading Checklist for Business Websites

Working through this list will cover the most impactful optimisations for most websites:

- Serve all fonts in WOFF2 format only
- Add `font-display: swap` (or `optional` for maximum performance) to every `@font-face` rule
- Preload one or two critical above-fold fonts with `crossorigin` attribute
- Self-host fonts rather than loading from Google Fonts CDN
- Subset fonts to remove unused character ranges
- Limit total font file count to four or fewer (use variable fonts if you need multiple weights)
- Add fallback font metric overrides (`size-adjust`, `ascent-override`) to minimise CLS on font swap

None of these changes require a website rebuild. They can be applied to any website regardless of the technology it was built with, and each one moves the needle on real user experience metrics that Google factors into search rankings.

Fonts shape how visitors read and trust your content. Getting them right means they appear immediately, do not shift your layout, and do not inflate your page weight. The performance cost of a beautiful typeface should be close to zero with the right loading strategy in place.

[Web Design Paphos](https://webdesignpaphos.github.io/) helps businesses in Cyprus build fast, modern websites with optimised font loading and strong Core Web Vitals scores.
