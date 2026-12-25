---
title: "Touch Target Size: Why Tiny Buttons Cost You Customers"
description: "Small tap targets frustrate mobile visitors and fail WCAG 2.2. Learn the 24px and 44px rules, spacing tricks and CSS to make every button easy to tap."
author: "Web Design Paphos"
date: "2026-12-25"
category: "Web Design"
readTime: "8 min read"
---

Think about the last time you tried to tap a small link on your phone and hit the wrong one instead. Maybe you opened the wrong menu item, or tapped "Cancel" when you meant "Confirm". It is a small moment of frustration, but multiplied across thousands of visits it quietly drains enquiries, bookings and sales. Touch target size is one of the most overlooked parts of mobile design, and it is also now part of the accessibility standard that many sites are measured against.

This guide explains what touch targets are, what the numbers in WCAG 2.2 actually say, and how to fix the most common problems on a business website without redesigning everything.

## What Is a Touch Target?

A touch target (also called a tap target or pointer target) is the area of the screen that responds when someone taps, clicks or presses. Buttons, links, form fields, checkboxes, menu icons, social icons and close buttons are all targets.

The key idea is that the **target is the clickable area, not the visible graphic**. A 16px icon can have a 48px tappable area if you add padding around it. A beautiful, tiny text link might only have a 14px high hit area, even though it looks fine on a desktop monitor.

Fingertips are not precise. The average adult fingertip pad is roughly 10 to 14 millimetres wide, which translates to around 40 to 50 CSS pixels on a typical phone. Designing for a mouse cursor and then shrinking the layout for mobile is the root of most tap problems.

## What the Standards Say

There are two numbers worth remembering, and they are often confused.

### 24 by 24 CSS Pixels: The Compliance Minimum

WCAG 2.2 introduced Success Criterion 2.5.8, Target Size (Minimum), at Level AA. This is the level most accessibility policies and legal frameworks refer to. It requires that pointer targets are at least 24 by 24 CSS pixels, with a few exceptions:

- **Spacing:** a smaller target passes if a 24px circle centred on it does not overlap another target or that target's circle. In practice, a 24px target with enough breathing room around it is acceptable.
- **Inline targets:** links inside a sentence or paragraph are exempt, because their size is controlled by the surrounding text.
- **Equivalent controls:** if the same action is available through another target that does meet the size, the small one can stay.
- **User agent controlled:** default browser controls you have not restyled are exempt.
- **Essential:** where a specific size is genuinely required, such as a map pin.

### 44 by 44 CSS Pixels: The Enhanced Target

Success Criterion 2.5.5 (AAA) recommends 44 by 44 CSS pixels. At that size, no extra spacing is required. Apple's Human Interface Guidelines use 44 points as their baseline, and Google's Material Design recommends 48 density-independent pixels. These are not legal requirements, but they are good design goals because they match real finger sizes.

A sensible rule for a business website: **treat 24px as the absolute floor and aim for 44 to 48px for anything important**, such as the main call to action, the phone number button, form fields and the menu toggle.

## Where Small Targets Hide on Typical Websites

When we audit sites for local businesses, the same problems appear again and again.

### Icon-Only Controls

The hamburger menu, the search magnifier, the close "X" on a popup and social media icons in the footer are usually the worst offenders. Designers like them small and elegant. Visitors, especially older ones, struggle to hit them.

### Footer and Navigation Link Lists

A stack of links separated by only a few pixels is a classic problem. Each line of 14px text has a hit area barely taller than the text itself, and the next link sits right below. Mis-taps are almost guaranteed.

### Form Controls

Default checkboxes and radio buttons are around 13 to 16px. If your booking or contact form uses them and the label is not clickable, users need near-perfect aim. Dropdown arrows, date pickers and quantity steppers (the small plus and minus buttons) have the same issue.

### Cookie Banners and Popups

Tiny "Reject" links, grey text buttons and the dismiss cross on a modal are often under 20px. Because these appear on first visit, they shape the first impression of your site. If you are designing these, our guides on [cookie consent banners](/blog/cookie-consent-banner-design) and [popups and modals](/blog/website-popup-modal-design-guide) cover the wider layout questions.

### Carousel Dots and Pagination

Pagination dots are often 8px wide with 6px gaps. They look neat, but they are nearly impossible to use on a touchscreen.

## How to Fix Touch Targets with CSS

The good news is that most fixes are a few lines of CSS. You rarely need to change the visual design at all.

### Add Padding Instead of Making Icons Bigger

Keep the icon the size you like, and grow the clickable area around it:

```css
.icon-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 44px;
  min-height: 44px;
  padding: 10px;
}

.icon-button svg {
  width: 24px;
  height: 24px;
}
```

The icon still looks the same, but the button is now 44px square.

### Use a Pseudo-Element to Expand the Hit Area

When padding would disturb the layout, an invisible pseudo-element can extend the clickable zone:

```css
.close-button {
  position: relative;
}

.close-button::after {
  content: "";
  position: absolute;
  inset: -12px;
}
```

The negative inset makes the clickable area 12px larger in every direction without moving anything on screen. Just make sure expanded areas do not overlap neighbouring targets.

### Give Link Lists Vertical Space

For footer and menu links, increase the line height and padding:

```css
.footer-links a {
  display: block;
  padding-block: 12px;
}
```

Each link now has roughly a 44px tall hit area, and the text still looks tidy.

### Make Labels Clickable

Always connect a form label to its input so that tapping the text toggles the checkbox:

```html
<label class="check">
  <input type="checkbox" name="newsletter">
  Send me occasional updates
</label>
```

Then add padding to the label so the whole row is easy to hit.

### Use Pointer Media Queries

You can enlarge controls only on touchscreens, leaving desktop layouts compact:

```css
@media (pointer: coarse) {
  .button,
  .nav a,
  select,
  input {
    min-height: 48px;
  }
}
```

The `pointer: coarse` query matches devices where the main input is imprecise, such as phones and tablets, so you do not need to guess based on screen width.

## Spacing Matters as Much as Size

A 48px button is not helpful if it sits 2px away from another 48px button. Mis-taps often come from tight clusters of actions, especially two options with very different outcomes.

- Leave at least **8px of space** between adjacent targets, and more for destructive or irreversible actions.
- Do not place "Delete" or "Cancel order" right next to "Save" or "Confirm".
- Put the primary action in the thumb-friendly lower half of the screen where possible. Most people use phones one handed, so the top corners are the hardest to reach.
- On a sticky bottom bar, keep buttons full height and separate them clearly. Our guide to [sticky mobile CTA bars](/blog/sticky-mobile-cta-bar-design) goes into this pattern in more detail.

## Text Size, Inputs and Zoom

Touch comfort is not only about buttons. Two related details are worth checking:

- **Input font size:** if a text field uses a font size below 16px, iOS Safari automatically zooms the page when the field is focused. That sudden jump disorients users. Set form inputs to at least 16px.
- **Body text links:** inline links are exempt from the 24px rule, but you can still help. Slightly larger line height (1.5 to 1.7) gives fingers more room between lines, and underlined links with a clear colour are easier to spot and aim for.

## How to Test Your Own Site

You do not need a lab. A short audit takes less than an hour.

1. **Use a real phone.** Browse your own site with one thumb. Try the menu, the contact form, the call button and the footer. Anything that feels fiddly will feel worse for your customers.
2. **Run an automated check.** Lighthouse flags "tap targets are not sized appropriately" in its mobile report, and the axe DevTools extension includes a target size rule based on WCAG 2.2.
3. **Inspect in Chrome DevTools.** Select an element and check its computed box. If the clickable box is under 24px in either direction, fix it first.
4. **Watch someone else.** Ask a friend, a parent or a customer to complete a task on your site while you stay quiet. Count the mis-taps.
5. **Review analytics.** Rage clicks, repeated taps on the same spot, show up in tools such as Microsoft Clarity, which is free. Our guide to [heatmaps](/blog/website-heatmap-design-analysis) explains how to read that data.

## Why This Matters for Business

Good tap targets are not only an accessibility box to tick. They have a direct commercial effect:

- **Fewer abandoned forms.** Every mis-tap on a field or checkbox is a chance for the visitor to give up.
- **More calls and bookings.** In a tourist area like Paphos, a large share of visitors browse on phones while on the move, often one handed and in bright sunlight. A "Call now" or "Book" button that is easy to hit gets used.
- **Better accessibility.** People with tremors, limited dexterity, or temporary injuries benefit enormously, and so does everyone using a phone on a bumpy bus.
- **Legal and procurement readiness.** WCAG 2.2 AA is increasingly referenced in accessibility policies, including the European Accessibility Act, which affects many online services. Meeting the target size criterion is a straightforward way to move closer to compliance. For a wider overview, see our [practical accessibility guide](/blog/website-accessibility-practical-guide).

## A Quick Checklist

- Every interactive element is at least 24 by 24 CSS pixels, with 44 to 48px for key actions
- Icon-only buttons have padding or an expanded hit area
- Footer and menu links have vertical padding, not just line height
- Form labels are clickable and checkboxes have generous hit areas
- Adjacent targets have at least 8px of space
- Inputs use a 16px font size or larger
- Primary actions sit within easy thumb reach
- The site has been tested on a real phone, with a real thumb

## Final Thoughts

Touch target size is one of the cheapest improvements you can make to a website. It rarely requires a redesign, it costs a few lines of CSS, and it improves the experience for every visitor on a phone. Start with the menu button, the main call to action and your contact form, then work through the rest of the site.

[Web Design Paphos](https://webdesignpaphos.github.io/) helps businesses in Cyprus build fast, modern websites.
