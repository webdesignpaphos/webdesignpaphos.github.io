---
title: "Customisable Select Dropdowns: Style Forms Without JavaScript"
description: "Native select menus can finally be styled with pure CSS. Learn how appearance: base-select works, where it helps your forms, and how to ship it safely."
author: "Web Design Paphos"
date: "2026-12-28"
category: "Web Design"
readTime: "8 min read"
---

For almost thirty years, the humble dropdown has been the one form control designers could not truly style. You could change the font and the border of the closed box, but the moment a visitor clicked it, the browser or operating system took over and drew its own grey menu. That is why so many business websites ship a heavy JavaScript dropdown library just to make a booking form match the brand.

That is changing. Customisable select elements, powered by a single CSS value called `appearance: base-select`, let you style the closed button, the open menu and every option using ordinary CSS. Chrome shipped it in version 135, and Apple has announced support in Safari 27. In this guide we look at how it works, where it genuinely improves a business website, and how to roll it out without breaking anything for older browsers.

## Why the old dropdown problem mattered

A dropdown looks like a small detail, but it sits in the most valuable parts of a website: booking forms, quote requests, checkout pages and filters. When it looks out of place, the whole form feels less trustworthy.

### The cost of JavaScript replacements

The traditional fix was a custom dropdown built from `div` elements or a library such as Select2 or Choices.js. These work, but they come with real costs:

- **Extra weight.** Many dropdown libraries add 20 to 70 KB of JavaScript, which slows down loading on mobile connections.
- **Accessibility gaps.** Native selects give you keyboard navigation, screen reader support, type-ahead search and form validation for free. Rebuilt versions often lose at least one of these.
- **Mobile friction.** Native mobile pickers are familiar and easy to use with a thumb. Custom replacements frequently feel clumsy on touch screens.
- **Maintenance.** Every library update is something a developer has to test, and your site depends on it.

A native element that you can style removes all four problems at once.

## How customisable select works

The feature is built on a small set of new CSS and HTML pieces. You do not need to learn a new framework, only a few new hooks.

### Step 1: opt in with base-select

You apply `appearance: base-select` to both the select itself and its picker, which is the pop-up list of options:

```css
select,
::picker(select) {
  appearance: base-select;
}
```

That one declaration tells the browser to stop using the operating system look and give you a clean, minimal, styleable foundation. From this point you can use normal CSS properties such as `border-radius`, `padding`, `background`, `box-shadow` and `transition` on the button and the menu.

### Step 2: add the button and selectedcontent

To control what the closed dropdown displays, place a `<button>` as the first child of the select and put a `<selectedcontent>` element inside it:

```html
<select name="service">
  <button>
    <selectedcontent></selectedcontent>
  </button>
  <option value="website">New website</option>
  <option value="redesign">Website redesign</option>
  <option value="care">Monthly care plan</option>
</select>
```

The browser automatically copies the chosen option into `<selectedcontent>`, including any icons or formatting you placed inside the option. This is how you can show a small icon beside "Website redesign" in both the list and the closed box.

### Step 3: style the open menu

The open menu is targeted with `::picker(select)`. You can give it rounded corners, a shadow, a maximum height and an entry animation. Individual options can be styled with `option:hover` and `option:checked`, and the built-in tick mark can be restyled through `option::checkmark`.

```css
::picker(select) {
  border: 1px solid #d9d9e3;
  border-radius: 12px;
  padding: 6px;
  box-shadow: 0 12px 32px rgb(0 0 0 / 0.12);
}

option {
  padding: 10px 14px;
  border-radius: 8px;
}

option:hover,
option:focus-visible {
  background: #eef2ff;
}

option:checked {
  font-weight: 600;
}
```

You can also animate the arrow with `select:open::picker-icon { rotate: 180deg; }`, giving the control a polished feel with no script at all.

## What you get for free

The biggest argument for this approach is what you do not have to build. According to Chrome's guidance, the browser continues to handle focus management, top layer rendering and accessibility bindings. In practice that means:

- Arrow key, Home, End and type-ahead navigation still work.
- Screen readers announce the control as a select with the correct state.
- The menu always appears above other content, so it is never clipped by a container with `overflow: hidden`.
- Form submission and validation behave exactly as they did before.

Compare that with a hand-built dropdown, where every one of these behaviours is code you have to write and test.

## Practical uses for a business website

Not every dropdown needs restyling, but several are worth the effort.

### Booking and enquiry forms

A hotel, villa rental or restaurant form often asks for guests, room type or service. A branded select with clear spacing and a visible focus ring looks far more professional than the system default, and it keeps the look consistent across devices.

### Rich options with images or icons

Because options can contain HTML, you can build pickers that show a thumbnail next to each choice: a room photo beside "Sea view suite", a flag beside each language, or a small icon beside each service. Chrome calls this pattern a rich media picker. It is ideal for language switchers, which many Cyprus businesses need for English, Greek, Russian and other audiences.

### Filters and sorting

Shop pages and property listings rely on sort and filter menus. Styling them to match your buttons and cards gives the interface a coherent feel without adding a library.

## Browser support and safe rollout

Support is still new, so treat this as progressive enhancement. Chrome and other Chromium browsers support it today, Safari is joining with version 27, and MDN still labels the feature as having limited availability. Where it is not supported, the select simply falls back to the standard operating system dropdown. Nothing breaks, it just looks plainer.

### Wrap it in a feature query

The safest pattern is to put all customisation inside an `@supports` block so older browsers never see half-applied styles:

```css
@supports (appearance: base-select) {
  select,
  ::picker(select) {
    appearance: base-select;
  }
  /* all your custom styles here */
}
```

### Watch for these side effects

Chrome documents a few caveats worth knowing before you launch:

- **Mobile behaviour changes.** Opting in replaces the native mobile picker with a web-rendered menu in the top layer. Test it on a real phone, and make sure options have a touch target of at least 44 by 44 pixels.
- **Width is no longer automatic.** The select no longer sizes itself to its longest option, so set an explicit `min-width` or `width`.
- **Fallback text.** If you place icons inside options, include visually hidden text so unsupported browsers still show a readable label.
- **Fewer than a few options?** For two or three choices, radio buttons are often a better pattern than any dropdown.

## Accessibility checklist

A styled control is only good if everyone can use it. Before publishing, check the following:

1. **Focus indicator.** Give the select and each option a visible focus style with at least 3:1 contrast against the background.
2. **Text contrast.** Option text and the selected value need a 4.5:1 ratio against their backgrounds.
3. **Do not rely on colour alone.** Show the selected option with the checkmark or weight, not only a tint.
4. **Respect reduced motion.** Wrap opening animations in `@media (prefers-reduced-motion: no-preference)`.
5. **Keep a real label.** Every select needs a visible `<label>`. A placeholder-style first option is not a substitute.

## Should you use it now?

For most small business sites, yes, with the right expectations. If your forms currently load a JavaScript dropdown library, replacing it with a native customisable select can cut page weight, improve accessibility and simplify maintenance. If your audience is heavily on older browsers, or you need very unusual behaviour such as multi-select tagging, keep your current solution for now and revisit in a few months.

A sensible plan looks like this:

1. List every dropdown on your site and decide which ones really benefit from branding.
2. Add the `@supports` wrapper and style one form first.
3. Test on Chrome, Safari, Firefox and a real Android and iPhone device.
4. Measure form completion rate before and after, so you know it helped.

Small controls often decide whether a visitor finishes an enquiry or leaves. Giving them a clean, consistent, accessible dropdown is one of the cheapest design upgrades available in 2026, and it no longer requires a single line of JavaScript.

[Web Design Paphos](https://webdesignpaphos.github.io/) helps businesses in Cyprus build fast, modern websites.
