---
title: "CSS light-dark(): Build Light and Dark Themes With Half the Code"
description: "Learn how the CSS light-dark() function and color-scheme property simplify theming, cut stylesheet size, and give visitors the colours they prefer."
author: "Web Design Paphos"
date: "2027-01-02"
category: "Web Design"
readTime: "8 min read"
---

Supporting both a light and a dark appearance used to mean writing every colour twice. You would define your variables, wrap a second set inside a `prefers-color-scheme: dark` media query, and then hope nobody forgot to update one half when the brand colours changed. The CSS `light-dark()` function removes most of that duplication. It lets you declare both colours in a single line, and the browser picks the right one automatically.

This guide explains how the function works, how to build a complete theme around it, where it goes wrong, and how a business website can use it without adding a single line of JavaScript.

## What light-dark() Actually Does

The function takes two colour values. The first is used when the page is in a light colour scheme, the second when it is in a dark one:

```css
:root {
  color-scheme: light dark;
}

body {
  background: light-dark(#ffffff, #121417);
  color: light-dark(#1b1f24, #e8eaed);
}
```

That is the whole idea. There is no media query, no duplicated selector block, and no second list of variables. The browser reads the visitor's operating system setting and resolves each `light-dark()` call on its own.

### The color-scheme Property Is Required

`light-dark()` only works when the element has a `color-scheme` value that includes both options. If you forget `color-scheme: light dark`, the function always returns the light value, which is the most common reason people think it is broken.

Set it on the `:root` element rather than on `body`. Setting it on the root means scrollbars, form controls, and the page canvas all switch together. Set it only on `body` and you can end up with a dark page and a bright white scrollbar, which looks unfinished.

### What You Get for Free

Declaring `color-scheme` also tells the browser to restyle built-in interface elements. Checkboxes, text inputs, select menus, and scrollbars all adopt dark defaults. On a typical business site this removes a surprising amount of custom CSS, because you stop overriding form field backgrounds one by one.

## Building a Theme With Custom Properties

The real power appears when you combine `light-dark()` with CSS custom properties. Define your palette once at the top of the stylesheet and use the variables everywhere else:

```css
:root {
  color-scheme: light dark;

  --bg: light-dark(#fafaf9, #101214);
  --surface: light-dark(#ffffff, #1a1d21);
  --text: light-dark(#1c1917, #ece9e4);
  --muted: light-dark(#57534e, #a8a29e);
  --border: light-dark(#e7e5e4, #2e3238);
  --brand: light-dark(#0b6bcb, #6cb2ff);
}
```

Notice that the brand colour changes between modes. A deep blue that looks confident on white becomes muddy on a near-black background, so the dark value is a lighter, slightly less saturated tint. This is a design decision the function makes easy to express, because both values sit side by side where you can compare them.

### Designing the Dark Palette Properly

Dark mode is not simply an inverted light mode. A few practical rules keep it comfortable:

- **Avoid pure black.** A background such as `#101214` or `#121417` reduces harsh contrast and the smearing effect some people notice on OLED screens.
- **Avoid pure white text.** Off-white values around `#e8eaed` are easier to read for long passages.
- **Desaturate accent colours.** Vivid colours vibrate against dark backgrounds. Lighten and soften them.
- **Use lighter surfaces for elevation.** In light mode, shadows suggest depth. In dark mode, a slightly lighter card background does the same job better.
- **Re-check images.** Logos with transparent backgrounds and dark text can vanish completely on a dark canvas.

## Contrast Still Matters

Switching modes does not exempt you from accessibility rules. WCAG 2.2 requires a contrast ratio of at least 4.5:1 for body text and 3:1 for large text and interface components. Check both sides of every `light-dark()` pair, not just the one you designed first.

Free tools that make this quick include the WebAIM Contrast Checker, the contrast panel in Chrome DevTools, and the Colour Contrast Analyser desktop app. Test your muted text colour especially. Grey captions are the most frequent failure, because a grey that passes on white often drops below 4.5:1 on a dark surface.

If you already use modern colour spaces, you can pass `oklch()` values into `light-dark()` and keep lightness consistent between the two themes, which makes balanced palettes much easier to maintain.

## Letting Visitors Choose: Toggles and Overrides

By default the page follows the system setting, and for most business sites that is exactly right. Visitors who set their phone to dark mode in the evening get a dark site without doing anything.

If you do want a manual switch, `light-dark()` handles it neatly. Instead of swapping class names on every element, you change only the `color-scheme` value:

```css
:root { color-scheme: light dark; }
:root[data-theme="light"] { color-scheme: light; }
:root[data-theme="dark"]  { color-scheme: dark; }
```

A tiny script sets the `data-theme` attribute and saves the choice to `localStorage`. Every variable updates at once because the function resolves against whichever scheme is active.

You can also force one section to a fixed scheme. A dark footer or a dark hero banner on an otherwise light site is simply `color-scheme: dark` on that element, and everything inside it, including nested `light-dark()` values, adapts.

### Avoid the Flash of Wrong Theme

If you store a manual preference, read it in a small inline script in the `<head>` before the page paints. Otherwise visitors with a saved dark choice see a brief bright flash on every page load. If you only follow the system setting, this problem does not exist, which is another argument for keeping things simple.

## Browser Support and Fallbacks

`light-dark()` for colours has been available across current versions of Chrome, Edge, Safari, and Firefox since mid 2024, so it is safe for the great majority of visitors. For older browsers, provide a fallback by declaring a plain colour first:

```css
body {
  background: #ffffff;
  background: light-dark(#ffffff, #121417);
}
```

Browsers that do not understand the function ignore the second line and keep the light colour. Nothing breaks, and those visitors simply see your light theme.

## Where light-dark() Does Not Reach

There are a few limits worth knowing before you commit:

- **Colours only.** The function accepts colour values, so you cannot use it to swap an image, a font weight, or a spacing value. For a different hero photo in dark mode, you still need a `prefers-color-scheme` media query or a `<picture>` element with a media attribute.
- **Gradients.** You can use `light-dark()` inside the colour stops of a gradient, but you cannot pass a whole gradient as one of the two arguments.
- **Shadows and opacity.** Black shadows that look soft on white can disappear on dark backgrounds. Use the function on the shadow colour and raise the opacity in dark mode.
- **Third party widgets.** Embedded maps, booking tools, and chat widgets control their own styling. Check them in dark mode and choose vendors that support it.

## A Practical Migration Plan

If your current site uses a media query with duplicated variables, moving to `light-dark()` is a low risk clean-up:

1. Add `color-scheme: light dark` to `:root`.
2. Convert your colour variables one group at a time, starting with background and text.
3. Remove the old dark mode media query block once each variable is converted.
4. Test form fields, focus outlines, and buttons in both modes.
5. Run a contrast check on every pair.
6. Compare the final CSS file size. Many stylesheets shrink by 10 to 20 percent in the theming section alone.

Fewer lines also means fewer bugs. When a client changes their brand colour, you edit one line per colour instead of hunting through two separate blocks.

## Is Dark Mode Worth It for a Business Site?

Not every site needs a dark theme, but the cost has dropped to almost nothing. Industry surveys regularly report that a large share of smartphone users, often well over half, keep dark mode on at least part of the day. A website that ignores that setting can feel glaring at night, particularly for restaurants, hotels, and entertainment venues where visitors browse in the evening. For a tourism business in Cyprus, where many travellers plan trips on their phones after dinner, a comfortable evening experience is a genuine advantage.

Start small. Define a restrained palette, set `color-scheme`, test contrast, and ship. You can refine the dark theme later, because the structure is already in place.

[Web Design Paphos](https://webdesignpaphos.github.io/) helps businesses in Cyprus build fast, modern websites.
