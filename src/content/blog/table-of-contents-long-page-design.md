---
title: "Table of Contents Design for Long Pages: A Practical Guide"
description: "Long pages lose readers fast. Learn how to design a sticky table of contents with scrollspy, offset anchors and accessible markup that helps visitors navigate."
author: "Web Design Paphos"
date: "2026-12-30"
category: "Web Design"
readTime: "8 min read"
---

Long pages are everywhere on business websites now. Service pages that explain every option, pricing pages with comparison sections, guides, case studies and FAQ hubs can easily run to several thousand words. Visitors still need to find the one section they care about, and most will not scroll through everything to get there. A well designed table of contents (TOC) solves this. A badly designed one gets ignored or, worse, creates new problems.

This guide walks through when a table of contents is worth adding, how to design it, how to build the "you are here" highlighting known as scrollspy, and how to keep everything accessible.

## Why Long Pages Need In-Page Navigation

People scan before they read. On a long page they typically look for a signal that the content contains what they came for, then jump to it. Without a map of the page, two things happen:

- Visitors scroll blindly, lose their place, and leave.
- Returning visitors cannot find the section they read last time.

A table of contents provides an instant overview of the page structure. It works as a mini summary, as navigation, and as a way to share a deep link to a specific section. Nielsen Norman Group describes tables of contents as helpful for long content, and they also stress that the design details decide whether people actually notice and use them.

### When you should add one

As a rule of thumb, add a TOC when:

- The page has four or more clearly separate sections.
- The page is longer than roughly three to four screens on mobile.
- Visitors are likely to arrive wanting one specific part (pricing, delivery terms, a particular service).
- The page is reference style content such as documentation, policies or guides.

### When you should skip it

Do not add a TOC to a short landing page or a homepage. A landing page should lead visitors along one path toward one action, and a list of links to other sections gives them reasons to wander off. If your page is short enough to scan in two or three scrolls, spend the effort on clearer headings instead.

## Choosing the Right Placement

There are three common patterns, each with trade-offs.

### 1. Inline TOC at the top

A short list of links placed after the introduction. It is simple, works on every device and needs no JavaScript. The downside is that it scrolls away, so a reader deep in the page has to scroll back up to use it.

### 2. Sticky sidebar TOC

On desktop, a TOC pinned to a left or right rail stays visible while the reader scrolls. This is the best pattern for long reference content. Nielsen Norman Group notes that a sticky TOC remains available after the user scrolls, but their testing also showed that many users failed to notice it in some implementations. The lesson is to make it visible from the start, not hidden until the reader has scrolled.

### 3. Collapsible TOC on mobile

Narrow screens have no room for a sidebar. A common solution is a compact "On this page" bar fixed under the header that expands into the full list when tapped. Keep the tap target at least 44 by 44 pixels, and make sure it does not collide with a sticky call to action at the bottom of the screen.

## Label It Clearly

Use plain, expected labels such as "On this page" or "Table of contents". The US Web Design System recommends a clear title for its in-page navigation component, and for good reason: a vague label like "Quick links" can be mistaken for site navigation. Use a real heading element or an accessible name so screen reader users can identify the block.

## Writing Good TOC Entries

The TOC is only as good as your headings. Follow these principles:

- **Keep entries short.** Aim for under six words. Long headings wrap onto multiple lines in a narrow sidebar and become hard to scan.
- **Make them specific.** "Delivery times and costs" beats "More information".
- **Mirror the page headings exactly.** If the link says one thing and the section says another, readers feel misled.
- **Limit depth.** Show H2 headings only, or H2 with one level of H3. Three levels turns a helpful list into clutter.
- **Keep the list under about ten items.** If you need more, the page probably should be split in two.

## Scrollspy: Showing the Reader Where They Are

Scrollspy highlights the TOC link that matches the section currently in view. Nielsen Norman Group recommends marking the current section so users can see where they are in the article. It turns the TOC from a static list into a live progress map.

### The classic JavaScript approach

The most reliable technique today uses the IntersectionObserver API. You observe each section heading and toggle an active class on the matching link:

```js
const links = document.querySelectorAll('.toc a');
const sections = document.querySelectorAll('main h2[id]');

const observer = new IntersectionObserver((entries) => {
  entries.forEach((entry) => {
    if (entry.isIntersecting) {
      links.forEach((l) => l.removeAttribute('aria-current'));
      const active = document.querySelector(`.toc a[href="#${entry.target.id}"]`);
      if (active) active.setAttribute('aria-current', 'true');
    }
  });
}, { rootMargin: '0px 0px -70% 0px' });

sections.forEach((s) => observer.observe(s));
```

The `rootMargin` value makes a section count as active when its heading reaches the upper part of the screen, which feels more natural than waiting for it to be centred. Style the active link with `[aria-current="true"]` so the visual state and the semantic state are always in sync. Avoid scroll event listeners where possible, since they can hurt your Interaction to Next Paint score on slower phones.

### The emerging CSS approach

New CSS features such as `scroll-target-group` and the `:target-current` pseudo-class let the browser do the highlighting without any script. Sara Soueidan and Una Kravets have both published demos. Support is still limited, so treat it as progressive enhancement: build the TOC as a normal list of anchor links first, and let supporting browsers add the highlighting on top. The links must work perfectly without it.

## Fixing the Hidden Heading Problem

If your site has a sticky header, clicking a TOC link will often scroll the heading underneath the header, hiding it. This is one of the most common anchor link bugs on business websites. The fix is one line of CSS:

```css
h2[id], h3[id] {
  scroll-margin-top: 6rem;
}
```

Set the value to slightly more than your header height. If your header changes size on mobile, use a custom property so the offset stays in sync:

```css
:root { --header-h: 4rem; }
@media (min-width: 900px) { :root { --header-h: 5rem; } }
h2[id], h3[id] { scroll-margin-top: calc(var(--header-h) + 1rem); }
```

## Accessibility Checklist

An in-page navigation that is only usable with a mouse is a failure. Check each of these:

1. **Use a nav landmark.** Wrap the list in a `nav` element with an `aria-label` such as "On this page". The W3C in-page navigation tutorial recommends this so assistive technology users can find it quickly.
2. **Use real links.** Plain anchor elements with `href="#section-id"` give you keyboard and screen reader behaviour for free. Do not use buttons or clickable divs.
3. **Make sure every ID is unique** and matches the link exactly.
4. **Show focus.** Keep a visible focus outline on TOC links, and consider a focus style on the target heading after the jump.
5. **Respect reduced motion.** If you use smooth scrolling, wrap it in a media query:

```css
@media (prefers-reduced-motion: no-preference) {
  html { scroll-behavior: smooth; }
}
```

6. **Do not rely on colour alone** for the active state. Add a left border, bold weight or an indicator so it passes WCAG contrast and non-text contrast requirements.
7. **Treat scrollspy as a bonus.** The active highlight is a visual cue. The page must work fully without it.

## Mobile Details That Matter

- Collapse the TOC by default on phones, but show the current section name in the collapsed bar so the reader still has context.
- Close the expanded list after a link is tapped so the content is visible.
- Avoid stacking a sticky TOC bar, a sticky header and a sticky cookie banner. Three fixed layers can leave only half the screen for content.
- Test with the on-screen keyboard open if the page contains forms.

## Measuring Whether It Works

Do not assume the TOC helps. Check:

- **Click tracking:** which entries get clicked? Frequent clicks on one entry suggest that section should be higher on the page or have its own page.
- **Scroll depth:** do visitors who use the TOC go deeper into the page?
- **Heatmaps:** tools such as Microsoft Clarity (free) show whether the sidebar is noticed at all.
- **Conversion path:** if the TOC lets visitors jump straight to pricing, check whether enquiries rise or fall.

## A Simple Build Order

1. Audit your longest pages and pick the ones with four or more sections.
2. Clean up headings so each is short, specific and unique.
3. Add the nav list of anchor links with IDs on every heading.
4. Add `scroll-margin-top` to fix header overlap.
5. Style a sticky sidebar for desktop and a collapsible bar for mobile.
6. Add IntersectionObserver scrollspy with `aria-current`.
7. Test with keyboard only, a screen reader and reduced motion turned on.

## Final Thoughts

A table of contents is a small component with an outsized effect on long pages. It helps scanners, supports returning visitors, makes sections shareable and gives search engines a clearer picture of your structure. The details decide success: clear labelling, short entries, a visible placement, correct anchor offsets and proper accessibility. Get those right and your longest pages become the easiest ones to use.

[Web Design Paphos](https://webdesignpaphos.github.io/) helps businesses in Cyprus build fast, modern websites.
