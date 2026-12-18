---
title: "Better Headlines with CSS text-wrap Balance and Pretty"
description: "Fix awkward headline breaks and lonely last words with two small CSS properties. Learn when to use balance, pretty and how to test them safely."
author: "Web Design Paphos"
date: "2026-12-18"
category: "Web Design"
readTime: "7 min read"
---

Look closely at the headlines on most business websites and you will spot the same small flaw. A heading wraps onto a second line, and that second line contains a single word, sitting alone like a guest who arrived late. Paragraphs have the same issue: the final line holds one short word, leaving a ragged, unfinished look. Visitors may not consciously notice, but they feel that the page looks less polished.

For years, designers fixed this with manual line breaks, non-breaking spaces or JavaScript libraries. Today, two CSS values do the job in a single line each: `text-wrap: balance` and `text-wrap: pretty`. This guide explains what they do, where to use them, where not to, and how to roll them out on a real business website.

## Why Text Wrapping Matters for Design

Browsers wrap text using a "greedy" algorithm. It fits as many words as possible on the first line, then the next, and so on. It is fast and simple, but it knows nothing about aesthetics. The result is often a long first line followed by a very short one.

Typographers have a name for the problem. A short last line is often called an orphan or runt, and it creates uneven shapes in your layout. In a hero section, where the headline is the biggest element on the page, an unbalanced wrap is highly visible. It weakens the first impression and makes your design feel unfinished.

### What a visitor actually sees

Imagine a hero headline: "Book your villa cleaning service today". On a tablet it might wrap as:

- Line one: "Book your villa cleaning service"
- Line two: "today"

The word "today" hangs alone. With balanced wrapping, the same headline becomes two lines of similar length, which reads as a deliberate, designed block of text.

## How text-wrap: balance Works

The `balance` value tells the browser to distribute words so that every line in the block is roughly the same width. It does not change the container width or font size. It only changes where the line breaks fall.

```css
h1, h2, h3 {
  text-wrap: balance;
}
```

That is the entire implementation. Chrome and Edge have supported it since version 114, Firefox since 121, and Safari since 17.5 according to Chrome's documentation. Always check the current [Can I Use table](https://caniuse.com/text-wrap-balance) before relying on exact version numbers, as sources differ slightly on what counts as full or partial support.

### Where balance works best

- **Headlines and subheadings** of two to four lines
- **Short captions** under images
- **Card titles** in grids, where uneven wraps make rows look messy
- **Pull quotes** and testimonials of a few lines
- **Centred text** such as hero sections and call-to-action banners, where balance has the most visible effect

### Where balance should not be used

Balancing is more computationally expensive than normal wrapping, so browsers limit it to a small number of lines. Chrome limits it to around six lines, and Firefox to around ten. Beyond that limit, the property is simply ignored. Chrome's own advice is to apply it to headings and short blocks, not to whole pages or long paragraphs. Never put it on body copy.

There is also a design reason. Balanced text creates lines of similar length, which looks great in a heading but reads strangely in a long paragraph, where a natural ragged edge is expected.

## How text-wrap: pretty Works

If `balance` is for headlines, `pretty` is for paragraphs. It asks the browser to spend a little extra effort to avoid poor line breaks, primarily the single short word on the last line.

```css
p, li, blockquote {
  text-wrap: pretty;
}
```

In Chromium browsers, the algorithm focuses on the last few lines of a paragraph, and per Chrome's blog it targets orphans rather than every possible issue. WebKit describes its approach as preventing short lines, improving the rag of the right edge and reducing the need for hyphenation across the whole paragraph. Support is newer than balance, so confirm current status on [webstatus.dev](https://webstatus.dev) or Can I Use before you depend on it.

### The key point: it is progressive enhancement

Both properties degrade gracefully. If a visitor's browser does not understand them, the text wraps exactly as it always has. Nothing breaks, no layout shifts in a harmful way, and you do not need a fallback. This makes them ideal for production sites today.

## A Practical Implementation Plan

You do not need to redesign anything. Add a few lines to your global stylesheet and then review key pages.

### Step 1: Add the base rules

```css
:where(h1, h2, h3, h4) {
  text-wrap: balance;
}

:where(p, li, figcaption) {
  text-wrap: pretty;
}
```

Using `:where()` keeps specificity at zero, so any component can override the rule easily.

### Step 2: Combine with a sensible measure

Balance works best when the container has a maximum width. A heading that spans a very wide container will balance across a very wide area, which can look odd. Pair the property with a readable width:

```css
h1 {
  max-width: 20ch;
  text-wrap: balance;
}

p {
  max-width: 65ch;
}
```

Sixty to seventy-five characters per line is the traditional range for comfortable reading, and it also gives `pretty` a good canvas to work on.

### Step 3: Check centred sections first

Hero banners, pricing headers and call-to-action blocks are usually centred. These benefit most. Open each in a browser, resize the window from phone width to wide desktop and watch how the headline breaks.

### Step 4: Handle special cases

If a heading contains an element with `white-space: nowrap`, the balance may not behave as expected, as Chrome notes that it can conflict with that property. Reset it where necessary. For important phrases such as a phone number or a price, use a non-breaking space (`&nbsp;`) so they never split across lines.

## Testing and Measuring the Impact

Because the change is subtle, test it deliberately.

1. **Compare before and after** screenshots of your homepage at 360px, 768px and 1280px widths.
2. **Check translated pages.** On bilingual sites, such as English and Greek or Russian, word lengths differ and line breaks fall in different places. Balanced headings are especially helpful here. Our [multilingual website design guide](/blog/multilingual-website-design-guide/) covers other considerations for this.
3. **Watch performance.** Balancing a handful of headings has negligible cost. If you ever see slow rendering on very text-heavy pages, check that the property is not applied to long blocks.
4. **Test in several browsers.** Safari, Chrome and Firefox implement the algorithms differently, so line breaks may vary slightly. That is acceptable. The goal is to avoid the worst cases, not to match pixel for pixel.

## Common Mistakes to Avoid

- **Applying balance to everything** with a universal selector. This wastes browser effort and does nothing beyond the line limit.
- **Expecting it to fix a narrow container.** If your heading sits in a tiny column, no wrapping rule will make it look good. Fix the layout first.
- **Forgetting about hyphenation.** If you use `hyphens: auto` for long words in narrow mobile columns, test how it interacts with `pretty`.
- **Relying on it for emphasis.** Balanced text looks tidy, but it is not a replacement for good visual hierarchy. Our [visual hierarchy guide](/blog/visual-hierarchy-web-design-guide/) explains how size, weight and spacing guide the eye.

## Why This Small Detail Pays Off

Typography is one of the clearest signals of quality on a website. Visitors judge credibility in a fraction of a second, and tidy text helps your business look careful and professional. Unlike many design upgrades, this one costs almost nothing: two short CSS rules, no extra JavaScript, no added page weight, and no risk for older browsers.

It pairs well with other typography improvements such as [fluid type scaling with clamp()](/blog/fluid-typography-css-clamp/), well-chosen [web fonts](/blog/web-font-loading-performance-guide), and generous [white space](/blog/white-space-web-design-guide). Together they make a site feel considered and trustworthy.

If your own site still shows lonely single words on the second line of headlines, you can fix it this afternoon. Add the two rules, resize your browser, and enjoy the difference.

[Web Design Paphos](https://webdesignpaphos.github.io/) helps businesses in Cyprus build fast, modern websites.
