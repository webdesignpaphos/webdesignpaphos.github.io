---
title: "Colour Contrast in Website Design: Ratios, Tools and Common Mistakes"
description: "Learn the WCAG contrast ratios for text, buttons and form fields, how APCA fits in, and how to fix low contrast without losing your brand colours."
author: "Web Design Paphos"
date: "2026-12-23"
category: "Web Design"
readTime: "8 min read"
---

Low colour contrast is one of the most common problems on business websites, and one of the easiest to fix. Light grey text on a white background looks elegant in a design mockup. On a phone screen in bright Mediterranean sunlight, it becomes unreadable. This guide explains what contrast ratios actually mean, which numbers you need to hit, and how to keep your brand personality while making every page readable for every visitor.

## Why Contrast Matters for Business Websites

Contrast is the difference in brightness between two colours, usually text and its background. When it is too low, people squint, scroll past, or leave. That affects more people than you might expect:

- Around 1 in 12 men and 1 in 200 women have some form of colour vision deficiency.
- Almost everyone loses contrast sensitivity with age, so your older customers struggle first.
- Anyone using a phone outdoors, with a dimmed screen, or on a cheap display is effectively a low-vision user for that moment.

There is also a legal and commercial angle. The European Accessibility Act began applying to many consumer-facing digital services in June 2025, and accessibility standards across the EU point to WCAG 2.1 and 2.2 Level AA. Even if your business is not directly covered, meeting the same standard is sensible protection and good manners. Readable pages convert better, too.

## The Numbers You Need to Know

The Web Content Accessibility Guidelines (WCAG) measure contrast as a ratio from 1:1 (no difference, such as white on white) to 21:1 (black on white). Level AA is the standard most sites should target.

### Text contrast (Success Criterion 1.4.3)

- **Normal text:** at least 4.5:1 against its background.
- **Large text:** at least 3:1. Large means 18pt (24px) or bigger, or 14pt (about 18.5px) bold or bigger.
- **Level AAA (enhanced):** 7:1 for normal text and 4.5:1 for large text. Worth aiming for on long reading content.

Be strict about the maths. A ratio of 4.47:1 fails; the W3C is clear that values must not be rounded up. That mid-grey you thought was "close enough" is a fail.

### Non-text contrast (Success Criterion 1.4.11)

This rule, added in WCAG 2.1, is the one most websites break. Interface components and the graphics needed to understand them need at least **3:1** against neighbouring colours. In practice:

- **Form field borders:** a pale grey border on a white page fails. The W3C's own example, a #787878 border on white, lands at exactly 3:1.
- **Buttons:** if the button has no visible border or text label that identifies it, the fill colour needs 3:1 against the page.
- **Focus rings:** the outline that shows keyboard focus must reach 3:1 against the colours around it.
- **Checked and selected states:** the tick in a checkbox, the active tab, the selected radio button.
- **Icons and chart elements:** anything that carries meaning on its own.

Disabled controls are exempt, and so is pure decoration such as a background flourish.

## Common Contrast Mistakes We See

### Grey placeholder and helper text

Placeholder text in form fields is often a faint grey such as #AAAAAA, which gives only about 2.3:1 on white. If a field depends on its placeholder to explain itself, that text must meet 4.5:1. Better still, use a visible label above the field and keep the placeholder for short examples.

### Text over photographs

Hero sections with white text over a photo are a classic trap. The contrast changes across the image, so one corner passes and another fails. Fixes that work:

- Add a dark gradient overlay (for example, rgba(0,0,0,0.5)) behind the text.
- Place the text on a solid or semi-opaque panel.
- Test the lightest part of the image under the text, not the average.

### Brand colours used for everything

Many brand palettes include a bright orange, teal or yellow that looks great as an accent but fails as a text colour. White text on a #F5A623 orange button scores around 2:1. The answer is rarely to abandon the brand colour. Darken it for text and buttons, or switch the label to a dark colour. Dark navy text on that same orange gives well over 8:1.

### Links that rely on colour alone

If links in body text differ from surrounding text only by colour, the link colour needs 3:1 against the body text colour as well as 4.5:1 against the background, or you must add another cue such as an underline. The simplest solution is to underline links. It is also the clearest for everyone.

### Dark mode left untested

A palette that passes in light mode can fail in dark mode, and pure white on pure black can feel harsh. Test both themes separately. Our guide to [dark mode design](/blog/dark-mode-website-design) covers this in detail.

## WCAG 2.2 vs APCA: What Is Going On?

You may have heard that WCAG 3 will replace the contrast formula with something called APCA, the Advanced Perceptual Contrast Algorithm. Here is the practical situation in 2026.

- **WCAG 3 is still a draft.** Its contrast method has not been settled, and APCA's place in it is disputed within the W3C working group.
- **WCAG 2.2 remains the standard** for compliance, procurement and legal reference. Meeting it is what you should do today.
- **APCA is a useful second opinion.** It calculates a lightness contrast value (Lc) that accounts for font size, weight and whether text is dark on light or light on dark. It tends to be stricter for small body text and more forgiving for some bold, large text.

The WCAG 2 formula is known to produce odd results in places, particularly with dark backgrounds, where some combinations pass on paper but feel weak to read. A sensible approach is to treat WCAG 2.2 as the pass mark and APCA as a sanity check for dark themes and thin, small type.

## Tools to Check Contrast

You do not need to calculate anything by hand.

- **WebAIM Contrast Checker:** paste two hex codes and get the ratio and pass or fail for each level. Free and simple.
- **Chrome DevTools:** inspect any element, click the colour swatch, and the picker shows the ratio with a line marking the passing threshold.
- **Lighthouse and axe DevTools:** scan a whole page and list every failing element.
- **Stark and Figma contrast plugins:** catch problems at design stage, before a line of code is written.
- **Myndex APCA calculator:** shows WCAG and APCA results side by side.
- **Colour blindness simulators:** Chrome DevTools can emulate protanopia, deuteranopia and tritanopia under the Rendering panel.

## Building Contrast Into Your Palette

The cheapest time to fix contrast is when you choose your colours. Build a palette with contrast in mind from the start.

### Create tints and shades for each brand colour

For each main colour, define a scale from very light to very dark, for example 100 to 900. Then decide in advance which pairs are allowed. Shade 700 or darker on shade 50 passes for text; shade 500 is for decorative use only. Our guides to [design tokens](/blog/design-tokens-website-consistency) and [building a colour palette](/blog/website-colour-palette-guide) show how to organise this.

### Use CSS custom properties for approved pairs

```css
:root {
  --text: #1b1f2a;        /* 15.4:1 on --surface */
  --surface: #ffffff;
  --brand: #0b5cad;       /* 6.6:1 on white */
  --brand-contrast: #ffffff;
  --border-input: #767676; /* 4.5:1 on white */
}

.button {
  background: var(--brand);
  color: var(--brand-contrast);
}
```

When approved pairs live in one place, nobody can accidentally put light grey text on white three months later.

### Pick a modern colour space for scales

Perceptually uniform colour spaces make it much easier to create scales where lightness steps are predictable. See our guide to [OKLCH colour in CSS](/blog/oklch-color-css-design-guide) for how to generate accessible shades.

### Never rely on colour alone

Error messages that are only red, charts that differ only by hue, and stock indicators that are only green or amber all fail colour blind users. Add an icon, a label or a pattern. A red border on a form field should come with an error message in words.

## A Practical Contrast Audit in 30 Minutes

You can review your own site this afternoon.

1. **List your colours.** Write down every text and background colour pair in use: body text, headings, footer, buttons, links, form fields, banners.
2. **Check each pair** in the WebAIM checker. Mark anything below 4.5:1 for text or 3:1 for components.
3. **Run Lighthouse** in Chrome on your home page, contact page and one service page. Fix every contrast item it flags.
4. **Check states.** Hover, focus, active and error states are often forgotten. Tab through the page with your keyboard and confirm the focus ring is visible everywhere.
5. **Test on a real phone** outdoors or at low brightness. If you cannot read it comfortably, neither can your customers.
6. **Fix at the source.** Update the colour variable, not individual pages, so the fix applies everywhere.

## Does Accessible Contrast Mean Boring Design?

No. High contrast does not mean black and white only. Some of the most striking websites use deep navy with warm cream, charcoal with a vivid accent, or rich forest green with soft off-white. The trick is to use bold accents for large shapes, borders and highlights, and to reserve very readable pairs for text and controls. A pale background with dark, saturated text can look refined and premium. Contrast is a constraint that usually improves visual hierarchy, because it forces you to decide what really matters on the page. See our notes on [visual hierarchy](/blog/visual-hierarchy-web-design-guide) for more.

## Quick Reference

- Normal text: 4.5:1 minimum
- Large text (24px, or 18.5px bold): 3:1 minimum
- Buttons, input borders, icons, focus rings: 3:1 minimum
- Do not round ratios up
- Text over images needs an overlay or panel
- Underline body links
- Test dark mode separately
- Check WCAG 2.2 first, APCA as a second opinion

Good contrast is a small change with a big payoff: more readable pages, fewer abandoned forms, better accessibility compliance and a more professional impression. For wider coverage of the topic, read our [practical accessibility guide](/blog/website-accessibility-practical-guide).

[Web Design Paphos](https://webdesignpaphos.github.io/) helps businesses in Cyprus build fast, modern websites.
