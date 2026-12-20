---
title: "Reduced Motion: How to Design Animations Everyone Can Use"
description: "Learn how prefers-reduced-motion works and how to design website animations that stay polished without making visitors dizzy or uncomfortable."
author: "Web Design Paphos"
date: "2026-12-20"
category: "Web Design"
readTime: "8 min read"
---

Animation is one of the fastest ways to make a website feel modern. Sliding panels, parallax backgrounds, zooming images and animated counters all add polish. But for a meaningful share of your visitors, those same effects can cause dizziness, nausea, headaches or simple distraction. Designing for reduced motion is not about removing personality from your site. It is about giving every visitor a comfortable experience, and it is easier than most business owners expect.

## Why Motion Can Be a Problem

Vestibular disorders affect the inner ear and the brain's sense of balance. For people with these conditions, large movements on screen can trigger the same symptoms as motion sickness in a car or on a boat. Research cited by accessibility groups suggests that tens of millions of people worldwide live with some form of vestibular dysfunction, and many more experience migraines, epilepsy, ADHD or anxiety that make busy interfaces harder to use.

The effects that cause the most trouble are well known:

- **Parallax scrolling**, where background and foreground layers move at different speeds
- **Large scaling or zooming**, such as an image that expands as you scroll
- **Panning and sliding** of big page areas
- **Auto-playing video backgrounds** and endless looping animation
- **Flashing or rapidly blinking content**, which can trigger seizures in people with photosensitive epilepsy

Motion also affects people without any diagnosed condition. Someone reading on a phone in bright sunlight, on a bus, or while tired will find a calm page easier to use than a restless one.

## Meet prefers-reduced-motion

Every major operating system has a setting that lets users ask for less motion. On iOS it lives under Settings, Accessibility, Motion. On macOS it is in System Settings, Accessibility, Display (the exact path varies by version). Windows and Android have equivalents. Browsers expose this choice to your CSS through a media feature called `prefers-reduced-motion`, which has been supported across all major browsers since January 2020.

The simplest use looks like this:

```css
@media (prefers-reduced-motion: reduce) {
  .hero-image {
    animation: none;
    transition: none;
  }
}
```

When a visitor has asked their device for reduced motion, those rules apply. Everyone else sees your full design.

### Two Approaches: Opt-Out or Opt-In

There are two ways to structure your CSS.

**Opt-out** means you write animations normally and then switch them off inside a `reduce` block. It is quick to retrofit onto an existing site.

**Opt-in** means you only add animation inside `@media (prefers-reduced-motion: no-preference)`. Visitors who have not stated a preference, and visitors whose browsers do not support the query, get a static page by default. This is the safer pattern for new builds because motion becomes something you deliberately add rather than something you forget to remove.

```css
.card {
  opacity: 1;
}

@media (prefers-reduced-motion: no-preference) {
  .card {
    animation: fade-up 0.6s ease-out both;
  }
}
```

## Reduce, Do Not Always Remove

A common mistake is to treat reduced motion as "turn everything off". The setting is really a request to minimise non-essential motion, especially the kind that moves large areas of the screen. Small, gentle changes are usually fine, and removing all feedback can make a site feel broken.

### Swap Movement for Fades

A parallax hero can become a static image. A section that slides in from the side can become a simple fade. Opacity and colour changes do not trigger vestibular symptoms the way travelling movement does, so they are a reliable replacement.

```css
@media (prefers-reduced-motion: reduce) {
  .reveal {
    transform: none;
    transition: opacity 0.3s linear;
  }
}
```

### Keep Useful Feedback

A button that changes colour on hover, a form field that gains a visible outline, or a menu that appears instantly all communicate state without movement. Keep these. The goal is to remove vestibular triggers, not to strip away usability.

### Never Rely on Motion Alone

If a shaking field is the only sign that a form has an error, someone with reduced motion enabled will miss it. Pair movement with text, icons and colour so the message survives when the animation does not.

## Handling Video, Carousels and Auto-Play

Moving media needs particular care.

- **Background video:** Replace it with a still poster image when reduced motion is requested. You can do this with a `<picture>` element, or by hiding the video in CSS and showing a static background instead.
- **Carousels:** Auto-advancing sliders should stop on reduced motion, and ideally always provide a visible pause button. Guidance from the W3C says anything that moves automatically for more than five seconds should be pausable.
- **Animated GIFs and Lottie files:** Check whether they loop. If they do, offer a static version or stop after a single play.
- **Audio:** Never auto-play sound. If video must start automatically, make it muted.

For a hospitality or tourism site in Cyprus, where full-screen hero videos of the coastline are popular, this approach lets you keep the visual drama for most visitors while still serving a calm still image to those who need it.

## Handling Motion in JavaScript

Some animations are driven by scripts, such as GSAP timelines, scroll libraries or canvas effects. CSS media queries will not stop those. Use `matchMedia` instead:

```js
const query = window.matchMedia('(prefers-reduced-motion: reduce)');

function setMotion() {
  document.documentElement.classList.toggle('reduce-motion', query.matches);
}

setMotion();
query.addEventListener('change', setMotion);
```

Listening for the `change` event matters. A visitor might switch the setting while your page is open, and your site should respond without needing a refresh. Libraries such as GSAP and Framer Motion also include built-in helpers for this check, so look at their documentation before writing your own.

## Add a Site-Level Motion Toggle

Not everyone knows the operating system setting exists, and some people want calm on one site but not on others. A small "Reduce animations" switch in your footer or accessibility menu gives them control. Store the choice in `localStorage` and apply the same `reduce-motion` class used above. This pattern is recommended by web.dev and costs very little to build.

## Mind the Flashing Rule

Under the WCAG guidelines, nothing on a page should flash more than three times in any one second. This is a hard safety threshold, not a preference. Rapid strobing effects, flashing banners and fast-switching colour animations can trigger seizures. If you use any of these, the reduced motion setting is not enough on its own; remove them entirely.

## How to Test Your Design

You do not need special equipment to check your work.

1. **Chrome or Edge DevTools:** Open the Command Menu, search "Emulate CSS prefers-reduced-motion" and choose "reduce". Reload and browse the whole page.
2. **Firefox:** In about:config, set `ui.prefersReducedMotion` to 1.
3. **A real device:** Turn on the setting on your phone and visit your own site. This often reveals effects you forgot about.
4. **Checklist:** Look for parallax, scroll-linked zooms, auto-playing video, sliding menus, animated page transitions and looping decorations.

Also consider the newer CSS features. Scroll-driven animations and view transitions are powerful, but they still need a reduced motion fallback. Wrap them in a `no-preference` query so they never run for users who asked for less.

## A Practical Starter Snippet

If you need a safety net for an existing site, this block calms nearly everything at once:

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

It is a blunt tool, so treat it as a starting point and then refine individual components, but it is far better than leaving motion untouched.

## The Business Case

Accessible motion is not only a matter of fairness. A calmer page tends to load faster because you ship fewer heavy effects. Visitors who would otherwise leave feeling unwell stay and read. And as accessibility rules tighten across Europe, including the European Accessibility Act that applies to many commercial websites, considering motion is part of building a site that is legally and ethically sound.

Start with an audit of your three most animated pages, add an opt-in `no-preference` wrapper around new effects, replace movement with fades under `reduce`, and test with DevTools. You will end up with a site that feels refined to everyone and welcoming to the people who need it most.

[Web Design Paphos](https://webdesignpaphos.github.io/) helps businesses in Cyprus build fast, modern websites.
