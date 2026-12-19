---
title: "Focus States and Keyboard Navigation: Design Them Properly"
description: "Learn how to design clear focus indicators, avoid hidden focus under sticky headers and meet WCAG 2.2 target size rules with practical CSS you can use today."
author: "Web Design Paphos"
date: "2026-12-19"
category: "Web Design"
readTime: "8 min read"
---

Press the Tab key on your own website right now. Watch what happens. If you cannot tell where you are on the page, or the highlight disappears behind your sticky header, you have found one of the most common and most overlooked problems in modern web design: broken focus states.

Focus states are the visual cue that shows which link, button or form field is currently active when someone navigates without a mouse. Keyboard users, screen reader users, people with motor impairments, and plenty of power users all rely on them. Yet many designers remove them because the default browser ring "looks ugly". This guide explains how to design focus states that look good, work well and meet the current WCAG 2.2 standard.

## Why Focus States Matter for Business Websites

It is easy to assume keyboard navigation is a niche concern. It is not. Consider who uses it:

- People with motor disabilities who cannot use a mouse precisely
- Screen reader users who move through links and buttons with the keyboard
- Anyone with a temporary injury, such as a broken wrist
- Laptop users with a faulty trackpad
- Power users who tab through long forms because it is faster

There is also a business case. A booking form that cannot be completed by keyboard loses customers silently. Nobody emails you to say the focus ring was invisible. They simply leave. For a hotel, restaurant or service business in Cyprus where the website is the main enquiry channel, that is lost revenue.

## The Biggest Mistake: outline: none

The single most common offence is this line of CSS:

```css
button, a, input {
  outline: none;
}
```

It usually gets added to remove the ring that appears when a mouse user clicks a button. The side effect is that keyboard users lose all feedback. WCAG success criterion 2.4.7 (Focus Visible, Level AA) requires that any keyboard operable interface has a visible focus indicator. Removing the outline without a replacement fails this requirement.

The fix is not to leave the ugly default. The fix is to design a better one.

## Use :focus-visible, Not :focus

The `:focus-visible` pseudo-class solves the original complaint. Browsers apply it only when the focus indicator is actually helpful, which in practice means keyboard navigation. A mouse click on a button does not trigger the ring, but a Tab key press does. Support is universal across modern browsers.

```css
:focus-visible {
  outline: 3px solid #1d4ed8;
  outline-offset: 3px;
  border-radius: 4px;
}
```

This one rule gives you a consistent, branded focus style across your whole site. You can then refine it for specific components.

### Why outline beats box-shadow

Many designers reach for `box-shadow` to draw focus rings because it follows rounded corners nicely. The problem is that box-shadow disappears in Windows High Contrast Mode (forced colours), while outlines are preserved. Outlines also now follow `border-radius` in modern browsers. Stick with outline, and use `outline-offset` to create breathing room.

## Designing a Focus Ring That Actually Works

A good focus indicator needs three qualities: it must be thick enough, contrast enough and be visible on every background your site uses.

### Thickness and contrast

WCAG 2.2 introduced criterion 2.4.13 (Focus Appearance) at Level AAA. It is not required for standard compliance, but it is an excellent target. The simplest way to satisfy it is a solid outline at least 2 CSS pixels thick that has a contrast ratio of at least 3:1 between its focused and unfocused states. A 3px outline is a comfortable choice that reads well on both phones and desktop monitors.

Even if you only aim for AA, the related non-text contrast criterion (1.4.11) asks for a 3:1 ratio for interface components against adjacent colours. Check your ring colour with a contrast checker such as the WebAIM Contrast Checker or the contrast panel in Chrome DevTools.

### The two-colour ring trick

A single blue ring can vanish on a blue hero section. A reliable fix is a two-tone indicator: a dark inner line and a light outer line, so at least one always contrasts with the background.

```css
:focus-visible {
  outline: 2px solid #ffffff;
  box-shadow: 0 0 0 5px #111827;
}
```

Here the outline survives forced colours mode, while the shadow gives the dark outer band in normal mode. This approach works on photos, gradients and dark footers alike.

### Match the shape of the component

A focus ring should hug the element. Rounded buttons should have rounded rings. Cards that are fully clickable should show the ring around the whole card, not just the title link inside. You can do this with the `:has()` selector or `:focus-within` on the card wrapper:

```css
.card:focus-within {
  outline: 3px solid #1d4ed8;
  outline-offset: 4px;
}
```

## Focus Not Obscured: The Sticky Header Problem

WCAG 2.2 added criterion 2.4.11 (Focus Not Obscured, Minimum) at Level AA. It says that when an element receives keyboard focus, it must not be entirely hidden by author-created content such as sticky headers, cookie banners or chat widgets.

This is a real, common failure. Imagine a user tabbing down a long page. The next link scrolls into view, but it lands directly under your 90px sticky header. They cannot see what they are about to activate.

The fix is a single CSS property:

```css
html {
  scroll-padding-top: 100px;
}
```

`scroll-padding-top` tells the browser to leave that much space at the top when scrolling an element into view, including via keyboard focus. Set it to slightly more than your header height. If you have a bottom cookie bar or floating chat button, use `scroll-padding-bottom` too.

Also test your cookie consent banner. If it covers the bottom of the page and the Tab key lands on a link beneath it, that is a failure. Making the banner dismissible by keyboard, or placing it so it does not cover content, solves this.

## Target Size: Make Things Easy to Hit

Keyboard navigation is only half of the interaction story. WCAG 2.2 also added criterion 2.5.8 (Target Size, Minimum) at Level AA. Pointer targets must be at least 24 by 24 CSS pixels, unless there is enough spacing around smaller targets or an equivalent larger control exists nearby.

For real usability, treat 24px as the floor, not the goal. The stricter AAA guideline, 2.5.5, recommends 44 by 44 pixels, which matches Apple's long-standing guidance. Google's Material Design suggests 48 pixels.

Practical places where sites fail:

- Tiny social icons in the footer, packed tightly together
- Close buttons on modals and banners rendered at 16px
- Pagination links with no padding
- Checkbox and radio labels where only the small box is clickable

### Enlarge the hit area without changing the look

You do not have to make icons bigger visually. Add padding, or extend the clickable area with a pseudo-element:

```css
.icon-button {
  position: relative;
  width: 24px;
  height: 24px;
}
.icon-button::after {
  content: "";
  position: absolute;
  inset: -10px;
}
```

This gives a 44px touch area around a 24px icon. For form controls, always wrap the input and text in a `<label>` so the whole line is clickable.

## Logical Tab Order and Skip Links

A beautiful focus ring is useless if the order is wrong. The tab order should follow the visual reading order. The most common cause of confusing order is using CSS (`order`, `grid` placement or absolute positioning) to rearrange elements so that the visual layout no longer matches the HTML source. Keep the DOM order logical and avoid positive `tabindex` values such as `tabindex="5"`. Use only `tabindex="0"` for custom controls and `tabindex="-1"` for elements that need programmatic focus.

### Add a skip link

A keyboard user visiting your site must otherwise tab through every navigation item on every page. A skip link at the very top of the page lets them jump straight to the content.

```html
<a class="skip-link" href="#main">Skip to main content</a>
```

```css
.skip-link {
  position: absolute;
  left: -9999px;
}
.skip-link:focus-visible {
  left: 1rem;
  top: 1rem;
  background: #fff;
  padding: 0.75rem 1rem;
  z-index: 1000;
}
```

It stays hidden until focused, so it costs you nothing visually, and it is one of the cheapest accessibility wins available.

## Custom Components: Menus, Modals and Tabs

Native HTML elements such as `<button>`, `<a>` and `<input>` handle focus for free. Problems arise with custom widgets.

- **Dropdown menus:** Make sure they open with Enter or Space and close with Escape, and that focus returns to the trigger afterwards.
- **Modals:** When a modal opens, move focus inside it, trap focus there while it is open, and return focus to the button that opened it when it closes. The native `<dialog>` element with `showModal()` handles most of this for you.
- **Tabs and accordions:** Use buttons for headers, not clickable divs. A div is not focusable by default.
- **Carousels:** Controls must be reachable and operable, and any autoplay must be pausable.

If you use a framework component library, test its focus behaviour rather than assuming it is correct.

## How to Test in Five Minutes

You do not need expensive tools to find most problems.

1. **Unplug the mouse.** Tab through your homepage, a service page and your contact form. Can you always see where you are?
2. **Check every interactive element.** Links, buttons, form fields, menus, the cookie banner and the chat widget.
3. **Try Shift+Tab** to move backwards. Order should be sensible both ways.
4. **Run Lighthouse or axe DevTools.** Both flag missing focus styles and low contrast, though neither replaces manual testing.
5. **Test with a screen reader** such as NVDA on Windows or VoiceOver on Mac for at least one key journey, such as sending an enquiry.

Do this after every redesign and whenever you add a third-party widget, since those are the usual culprits.

## A Quick Checklist

- Never remove outlines without a visible replacement
- Use `:focus-visible` with a 3px outline and 3:1 contrast or better
- Consider a two-colour ring for varied backgrounds
- Add `scroll-padding-top` to account for sticky headers
- Keep interactive targets at least 24px, ideally 44px
- Keep DOM order aligned with visual order
- Provide a skip link
- Test with the keyboard alone before every launch

## Final Thoughts

Good focus design is invisible to most visitors and essential to some. It also tends to improve the experience for everyone: clearer buttons, larger tap areas and more logical page structure. Because the fixes are mostly a few lines of CSS, there is very little reason to leave them undone.

[Web Design Paphos](https://webdesignpaphos.github.io/) helps businesses in Cyprus build fast, modern websites.
