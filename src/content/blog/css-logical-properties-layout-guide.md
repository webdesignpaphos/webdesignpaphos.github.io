---
title: "CSS Logical Properties: Build Layouts That Adapt to Any Language"
description: "Replace left and right with logical CSS properties so one stylesheet handles English, Greek, Arabic and Russian sites with less code and fewer layout bugs."
author: "Web Design Paphos"
date: "2026-12-24"
category: "Web Design"
readTime: "8 min read"
---

If your business serves tourists, expats and locals, your website probably needs to speak more than one language. In Cyprus that often means English, Greek, Russian, and sometimes Arabic or Hebrew for visitors from the wider region. Each language brings its own text length, its own typography and, in some cases, its own reading direction. A layout built with `margin-left`, `padding-right` and `text-align: left` quietly assumes every visitor reads left to right. The moment that assumption breaks, spacing looks wrong, icons point the wrong way and buttons sit on the wrong side.

CSS logical properties solve this at the root. This guide explains what they are, how to map your existing CSS to them, and where they make a real difference for a business website.

## What Logical Properties Actually Are

Physical properties describe the screen: top, right, bottom, left. Logical properties describe the flow of content: the start and end of a line (the inline axis) and the start and end of a block of lines (the block axis).

In English, the inline axis runs left to right and the block axis runs top to bottom. In Arabic, the inline axis runs right to left. In traditional Japanese, text flows vertically. Logical properties follow whichever direction the page uses, so you write the rule once and the browser flips it when needed.

MDN describes them as a way to lay out content according to the document's writing mode and direction rather than the physical dimensions of the viewport. That is the whole idea.

## The Mapping Cheat Sheet

You do not need to learn a new system from scratch. Almost every physical property has a direct logical equivalent.

### Spacing

- `margin-left` becomes `margin-inline-start`
- `margin-right` becomes `margin-inline-end`
- `margin-top` becomes `margin-block-start`
- `margin-bottom` becomes `margin-block-end`
- `padding-left` and `padding-right` become `padding-inline-start` and `padding-inline-end`

There are also handy shorthands. `margin-inline: auto` centres a block. `padding-inline: 1.5rem` adds equal padding at both ends of a line. `padding-block: 3rem` adds vertical padding at the top and bottom. These shorthands often replace two or four lines of old CSS with one.

### Sizing

- `width` becomes `inline-size`
- `height` becomes `block-size`
- `max-width` becomes `max-inline-size`
- `min-height` becomes `min-block-size`

You can keep using `width` and `height` for things that are genuinely physical, such as an image with a fixed aspect ratio. For text containers, `max-inline-size: 65ch` is a clean way to set a comfortable reading width in any writing mode.

### Positioning and Borders

- `left` and `right` become `inset-inline-start` and `inset-inline-end`
- `top` and `bottom` become `inset-block-start` and `inset-block-end`
- `inset: 0` is a shorthand for all four sides
- `border-left` becomes `border-inline-start`
- `border-top-left-radius` becomes `border-start-start-radius`

### Text Alignment

Use `text-align: start` and `text-align: end` instead of `left` and `right`. For floats, use `float: inline-start`.

## A Practical Example: The Quote Block

Here is a pull quote with an accent line, written the old way:

```css
.quote {
  border-left: 4px solid #0a7c8c;
  padding-left: 1.25rem;
  margin-left: 2rem;
  text-align: left;
}
```

And the logical version:

```css
.quote {
  border-inline-start: 4px solid #0a7c8c;
  padding-inline-start: 1.25rem;
  margin-inline-start: 2rem;
  text-align: start;
}
```

On the English page nothing changes visually. On an Arabic or Hebrew page, set `dir="rtl"` on the `html` element and the accent line, padding and margin all move to the right automatically. You wrote no extra override and no separate RTL stylesheet.

## Setting Up Direction Correctly

Logical properties only help if the browser knows the direction. Two settings matter:

1. Add `lang` and `dir` to the root element, for example `<html lang="ar" dir="rtl">`. Keep `dir="ltr"` for English, Greek and Russian.
2. Avoid forcing direction in CSS with the `direction` property unless you have a specific reason. The HTML attribute is more reliable and is understood by assistive technology.

For pages that mix directions, such as an English paragraph containing an Arabic name, use `dir="auto"` on user-generated content or wrap the fragment in a `bdi` element. This prevents punctuation from jumping to the wrong end of a line.

## Things That Still Need Manual Attention

Logical properties handle spacing and alignment, but they are not magic. A few items need your judgement.

### Directional Icons

An arrow pointing right on a "Next" button should point left in an RTL layout. Logical properties do not flip images. The simplest fix is to use a CSS transform scoped to RTL:

```css
[dir="rtl"] .icon-arrow {
  transform: scaleX(-1);
}
```

Do not flip logos, photos, clocks or icons with text in them. Only flip icons that imply direction, such as arrows, chevrons and progress indicators.

### Transforms and Animations

`translateX(20px)` is physical. A slide-in animation that starts on the left will still start on the left in RTL. Use a CSS custom property that you flip per direction, for example `--dir: 1` for LTR and `--dir: -1` for RTL, then write `translateX(calc(20px * var(--dir)))`.

### Gradients and Shadows

`linear-gradient(to right, ...)` and `box-shadow: 4px 0 ...` are physical. If a shadow should sit on the start edge of a panel, you may need an RTL override. These cases are rare, but check them.

### Flexbox and Grid

Good news: Flexbox and Grid already follow the writing direction. `flex-direction: row` places the first item at the start edge, so it flips in RTL automatically. Avoid using `row-reverse` as a styling trick, because combined with RTL it can double-flip and confuse keyboard tab order.

## Why This Helps Even if You Only Have One Language

SitePoint and others make a fair point: logical properties are not only for multilingual sites. There are three everyday benefits.

**Fewer overrides.** A component built with logical properties does not need a second set of rules when you add a language later. Retrofitting a physical stylesheet for RTL commonly means auditing hundreds of declarations.

**Shorter CSS.** `margin-inline: auto` and `padding-block: 2rem` replace multi-line physical rules, so your stylesheet is easier to read and maintain.

**Future-proofing.** If a client later wants Greek or Russian pages with longer words, or an Arabic version for Gulf visitors, your layout is ready.

## Pairing With Other Modern CSS

Logical properties work well with other features you may already use:

- **Container queries** can use `inline-size` as the query axis, so components respond to their available width regardless of writing mode.
- **CSS Grid and subgrid** keep columns aligned in both directions.
- **Fluid typography** with `clamp()` helps when a translated heading is 30 to 40 percent longer than the English original. German and Russian often run noticeably longer than English, so test headings and buttons with real translated text, not placeholder Latin.

## Browser Support and Fallbacks

All current major browsers support the core logical properties: margin, padding, border, inset, and the sizing keywords. Internet Explorer 11 does not, but it is no longer a realistic target for a business site in 2026. If your analytics show a surprising share of very old browsers, you can declare the physical property first and the logical one after it, since browsers that understand the logical version will use it:

```css
.card {
  margin-left: 1rem;
  margin-inline-start: 1rem;
}
```

One common pitfall is mixing physical and logical properties on the same element for the same side. They compete in the cascade and the last one wins, which causes confusing bugs. Pick one approach per component.

## A Migration Plan You Can Follow

You do not need to rewrite your whole site in a day. Work in this order:

1. **Audit.** Search your stylesheet for `left`, `right`, `margin-left`, `padding-right`, `border-left`, `float` and `text-align`. A quick find in your editor gives you the full list.
2. **Convert text containers first.** Articles, quotes, lists and form labels benefit most.
3. **Convert components next.** Cards, buttons with icons, navigation and badges.
4. **Handle the exceptions.** Flip directional icons, animations and gradients.
5. **Test.** Add `dir="rtl"` to the root element in your browser dev tools and scroll through every page. Look for text that hugs the wrong edge, overlapping elements and arrows pointing the wrong way. Browser dev tools make this a ten-second check.
6. **Lint.** Tools such as Stylelint have rules that flag physical properties, which keeps new code consistent.

For a typical small business site, this migration takes a few hours and pays off the first time you add a language.

## Practical Tips for Multilingual Business Sites

- Use `text-align: start` for body copy and reserve `center` for headings and short CTAs.
- Set `max-inline-size` in `ch` units for readable line lengths in every language.
- Choose fonts with good coverage for Greek, Cyrillic and Arabic scripts. Variable fonts such as Noto or Inter can reduce the number of files you load.
- Give buttons flexible padding with `padding-inline` instead of fixed widths, because translated labels vary in length.
- Keep your language switcher in a predictable place, and use `hreflang` links so search engines serve the right version.

## Conclusion

Logical properties are one of the cheapest upgrades you can make to a stylesheet. They cost almost nothing to learn, they produce shorter and cleaner CSS, and they make adding a language a design task instead of a rewrite. Start with your text containers, test with `dir="rtl"` in the dev tools, and handle the few direction-sensitive details by hand.

[Web Design Paphos](https://webdesignpaphos.github.io/) helps businesses in Cyprus build fast, modern websites.
