---
title: "CSS Scroll State Queries: Smarter Sticky Headers Without JavaScript"
description: "Learn how CSS scroll-state container queries let sticky headers, carousels and scroll areas react to scrolling with no JavaScript. A practical guide for business sites."
author: "Web Design Paphos"
date: "2026-12-22"
category: "Web Design"
readTime: "8 min read"
---

For years, making a website respond to scrolling meant writing JavaScript. You listened to scroll events, measured positions, toggled a class, and hoped the result did not make the page janky. A sticky header that shrinks after you scroll, a carousel that highlights the centred card, a scrolling panel that shows a fade only when more content is hidden: all of these needed scripts.

CSS scroll-state container queries change that. They let the browser tell your stylesheet what a scrolling element is doing right now, so the design can react with pure CSS. This guide explains what they are, where they help a business website, and how to use them safely.

## What Are Scroll State Queries?

You may already know container queries, which let a component change its styling based on the size of its container. Scroll-state queries extend the same idea. Instead of asking "how wide is my container?", you ask "what is my container doing while the user scrolls?".

They arrived in Chrome 133 and are described in the CSS Conditional Rules Level 5 specification draft. The browser already tracks this information internally for sticky positioning, scroll snapping and overflow. Scroll-state queries simply expose it to CSS.

There are three main states you can query:

- **stuck**: is a sticky element currently pinned to an edge of its scroll container?
- **snapped**: is an element currently snapped into place by scroll snapping?
- **scrollable**: can the container still be scrolled in a given direction?

Because the browser handles the detection, there is no scroll listener, no layout measuring and no risk of a script slowing down the main thread. That matters for Core Web Vitals, particularly Interaction to Next Paint, where heavy scroll handlers can hurt scores.

## The Basic Setup

The pattern has two parts. First, you mark the element you want to observe as a scroll-state container. Second, you write a container query for the state you care about, and apply it to a child element.

```css
.site-header {
  position: sticky;
  top: 0;
  container-type: scroll-state;
  container-name: header;
}

.site-header .inner {
  padding-block: 1.5rem;
  transition: padding 0.25s ease, box-shadow 0.25s ease;
}

@container header scroll-state(stuck: top) {
  .site-header .inner {
    padding-block: 0.5rem;
    box-shadow: 0 2px 12px rgb(0 0 0 / 0.12);
  }
}
```

Two details trip people up. The element you style must be a child of the container, not the container itself, because a query cannot style the thing it is measuring. And you should always give the container a name, as in `container-name: header`. Scroll-state queries can nest, and unnamed containers can collide with each other.

## Practical Use Cases for Business Websites

### 1. A Sticky Header That Calms Down After Scrolling

This is the most common and most useful application. A tall header with a large logo looks impressive at the top of the page, but it eats valuable screen space once the visitor starts reading. On a phone, a 120 pixel header can cover more than 15% of the viewport.

With a stuck query you can shrink the padding, reduce the logo, and add a subtle shadow only when the header is actually pinned. When the visitor scrolls back to the top, everything returns to the roomy layout. No JavaScript, and no flash of unstyled content on load, since the state is known at render time.

If you want more background on header patterns, our guide to [sticky header design](/blog/sticky-header-design-guide) covers the layout decisions in detail.

### 2. Scroll Areas That Show Where There Is More

A common usability problem is the hidden overflow. A pricing table, a list of reviews or a set of tabs scrolls horizontally, but nothing tells the visitor. Many people never discover the content on the right.

The scrollable query solves this. You can show a soft fade on the right edge only while there is more content to scroll to, and remove it when the user reaches the end:

```css
.table-wrap {
  container-type: scroll-state;
  overflow-x: auto;
}

.table-wrap .fade {
  opacity: 0;
  transition: opacity 0.2s;
}

@container scroll-state(scrollable: right) {
  .table-wrap .fade {
    opacity: 1;
  }
}
```

This is a small detail, but it makes comparison tables, menus and galleries feel much more finished on mobile.

### 3. Highlighting the Active Card in a Carousel

If you use scroll snapping for a testimonial slider or a product row, the snapped query can mark which item is currently locked in place. You can scale it up slightly, restore full opacity, and dim the neighbours. Previously this needed an Intersection Observer script. Now it is a few lines of CSS.

Pair this with the ideas in our post on [CSS scroll snap](/blog/css-scroll-snap-website-design) for a complete native carousel with no libraries.

### 4. Floating Call-to-Action Buttons

A booking or contact button that sits in a sticky bar can change appearance when it becomes stuck. For example, a restaurant or hotel could show a full "Reserve a table" label while the bar is in its natural position, then collapse to a compact icon button once it is pinned to the bottom of the screen. This keeps the call to action visible without covering content.

## Browser Support and Progressive Enhancement

Support is the honest caveat. Scroll-state queries shipped in Chromium browsers first, so Chrome and Edge users get the full effect, while support in Safari and Firefox has lagged behind. Always check current figures on MDN or webstatus.dev before relying on a feature.

The good news is that these queries are ideal for progressive enhancement. In a browser that does not understand them, the header still sticks, the table still scrolls, and the carousel still snaps. The visitor simply misses the extra polish. To keep things tidy, wrap your rules in a feature check:

```css
@supports (container-type: scroll-state) {
  /* scroll-state rules here */
}
```

The golden rule: never put essential information or functionality behind a scroll-state query. Use it for refinement only. A header that fails to shrink is a non-issue. A button that fails to appear is a problem.

## Accessibility and Motion Considerations

Anything that animates on scroll should respect users who prefer reduced motion. Wrap your transitions in a media query:

```css
@media (prefers-reduced-motion: reduce) {
  .site-header .inner {
    transition: none;
  }
}
```

Also keep these points in mind:

- **Do not change layout size dramatically.** A header that jumps from 120 to 60 pixels can cause content to shift and may create a feedback loop if the change alters whether the element counts as stuck. Prefer changing padding, shadows and colours.
- **Maintain contrast.** If the header background changes when stuck, check that text still meets the WCAG 4.5:1 contrast ratio in both states.
- **Keep focus visible.** Sticky elements can hide content behind them when users tab through links. Use `scroll-padding-top` equal to the header height so focused items are not covered. Our [focus states guide](/blog/focus-states-keyboard-navigation-design) explains this further.

## Performance Benefits

Because scroll-state queries run inside the browser's own rendering pipeline, they avoid the cost of JavaScript scroll handlers. A typical scroll listener fires dozens of times per second and, if it reads layout properties, can force the browser to recalculate layout repeatedly. Even well written, debounced scripts add bytes to download and parse.

Replacing a 2 KB script with 10 lines of CSS is a small win on its own, but across a site with a header effect, a carousel highlight and a scroll hint, you can remove several hundred lines of code. Less code means fewer bugs, fewer dependencies to update, and faster pages on the mid-range phones that many visitors use.

## A Simple Implementation Checklist

1. Identify one scroll-based effect that already exists on your site, such as a shrinking header.
2. Remove the JavaScript and replace it with a named `container-type: scroll-state` container.
3. Style a child element inside the matching `@container` query.
4. Add a `@supports` check so older browsers fall back gracefully.
5. Add a `prefers-reduced-motion` rule.
6. Test in Chrome, Safari and Firefox, plus a real phone, and confirm nothing essential depends on the effect.
7. Run Lighthouse before and after to confirm no regression in layout shift or interaction timing.

## Is It Worth Using Now?

For most business websites, yes, as an enhancement. The risk is low because the fallback is simply the normal, unstyled behaviour. The reward is a site that feels more responsive and polished, with less JavaScript to maintain. Start small with a header or a scroll hint, measure the result, and expand from there.

The wider trend is clear: effects that once demanded scripts are moving into CSS, where they are faster, simpler and more accessible. Keeping up with these features helps your site stay lean and modern without relying on heavy frameworks.

[Web Design Paphos](https://webdesignpaphos.github.io/) helps businesses in Cyprus build fast, modern websites.
