---
title: "Auto-Growing Form Fields with CSS field-sizing"
description: "Learn how the CSS field-sizing property makes textareas and inputs grow with their content, with no JavaScript, and how to use it safely on business forms."
author: "Web Design Paphos"
date: "2027-01-01"
category: "Web Design"
readTime: "7 min read"
---

Anyone who has typed a long message into a tiny contact form knows the frustration. The box shows three lines, the text scrolls out of sight, and you cannot re-read what you just wrote without scrolling inside a postage-stamp window. For a business, that small friction can mean a lost enquiry. The good news is that modern CSS now solves this with a single property: `field-sizing`.

This guide explains what it does, where it helps, how to use it without breaking your layout, and what to do for visitors whose browsers do not support it yet.

## The Problem With Fixed-Size Form Fields

By default, a `<textarea>` has a fixed size of roughly two rows and twenty columns. An `<input>` has a fixed width too, regardless of what is typed inside. Designers have always worked around this in one of three ways:

- **Make the box big from the start.** This wastes vertical space and makes a form look intimidating, especially on a phone.
- **Let users drag the resize handle.** Almost nobody does. Most visitors do not realise the little corner grip exists, and on touch screens it is awkward to use.
- **Use a JavaScript snippet** that measures the content on every keystroke and adjusts the height. It works, but it adds code to maintain, can flicker, and breaks when scripts fail to load.

None of these is ideal. The first two hurt usability and the third adds weight and fragility to a page that should be simple.

## What field-sizing Actually Does

The `field-sizing` property tells the browser how to size a form control. It has two values:

- `fixed` is the default. The control keeps the traditional fixed size.
- `content` makes the control size itself to fit whatever is inside it, whether that is typed text or a placeholder.

The simplest usage is one line:

```css
textarea {
  field-sizing: content;
}
```

With that, a textarea begins small and grows line by line as the visitor types. Delete text and it shrinks again. No script, no resize observers, no layout jumps caused by a library loading late.

According to Chrome's documentation, the property is available from Chrome 123, and it applies to `textarea`, `input` and `select` elements alike. Always check MDN or Can I Use for the current state of Firefox and Safari support before you rely on it, because browser support changes quickly.

## Where It Helps Most on Business Websites

### Contact and enquiry forms

The message field is the most important part of most contact forms. A field that grows as the visitor writes feels responsive and lets them see their whole message at once, which encourages longer, more detailed enquiries. For a hotel, a villa rental company or a law office, detailed enquiries are far easier to answer than a vague one-liner.

### Quote request forms

Service businesses often ask visitors to describe a project. A growing textarea removes the visual pressure of a huge empty box while still giving plenty of room to people who have a lot to say.

### Review and feedback forms

Customers leaving feedback tend to write more when the field does not look like it limits them. Growing fields also make it easier to proofread before submitting.

### Select menus that fit their choice

With `field-sizing: content` on a `<select>`, the dropdown shrinks or grows to fit the currently selected option instead of always being as wide as the longest option. This is useful in compact layouts such as inline filters or booking bars, where a wide empty dropdown wastes space.

### Short inputs that match their content

An input for a postcode or a quantity does not need to span the whole row. Letting it size to its content (with a sensible minimum) produces tidier, more natural forms, for example a "Number of guests" field that is only as wide as the number inside it.

## A Practical, Safe Implementation

The one-line version is fine for a demo, but on a real site you want guardrails. Here is a pattern we recommend.

### Step 1: Set a width, let the height grow

If you allow a textarea to grow horizontally as well as vertically, it can get wider as someone types and push other elements around. Chrome's guidance is to give textareas an explicit width so only the height changes:

```css
textarea {
  field-sizing: content;
  width: 100%;
}
```

### Step 2: Set a minimum height

An empty field that shrinks to a single line looks cramped and can be missed. Give it a minimum height of about three lines:

```css
textarea {
  field-sizing: content;
  width: 100%;
  min-height: 6rem;
}
```

### Step 3: Cap the growth

Without a maximum, a visitor who pastes a huge document could stretch the form down the page. Add a maximum block size and allow scrolling after that point:

```css
textarea {
  field-sizing: content;
  width: 100%;
  min-height: 6rem;
  max-height: 20rem;
  overflow-y: auto;
}
```

Roughly 12 to 15 lines is a good ceiling for most contact forms. Beyond that, internal scrolling is perfectly acceptable.

### Step 4: Respect maxlength

If you use a `maxlength` attribute, MDN notes that the control stops growing when the character limit is reached. This works nicely with a visible character counter, so the field and the counter tell the same story.

### Step 5: Keep your styling consistent

Growing fields should still look like fields. Keep clear borders, visible focus outlines and generous padding. If you have already worked on keyboard focus styles, the new behaviour will sit happily alongside them. Contrast between the field border and the page background should meet at least 3:1, as recommended by WCAG for interface components.

## Handling Browsers Without Support

CSS is built for progressive enhancement, and this property is a textbook case. If a browser does not understand `field-sizing`, it ignores the line and shows the normal fixed-size textarea, which still works. Visitors simply get standard scrolling inside the box, exactly as they do today.

That means you do not need a polyfill for the basic experience. If you want the behaviour everywhere, you can wrap the rule in a feature query so that only supporting browsers receive the related styles:

```css
@supports (field-sizing: content) {
  textarea {
    field-sizing: content;
    min-height: 6rem;
    max-height: 20rem;
  }
}
```

In browsers that do not support it, the textarea keeps its default size and your layout is unchanged. This is much safer than a JavaScript approach, where a failure can leave a field stuck at the wrong size.

## Accessibility Considerations

Auto-growing fields are generally good for accessibility, but a few details matter:

- **Do not remove the visible label.** A growing field does not replace a proper `<label>`. Placeholder text disappears as soon as someone types.
- **Avoid sudden layout shifts.** If the form sits above important content, a growing field pushes that content down. This is normal, but make sure buttons stay reachable and the submit button does not jump out from under a finger on mobile.
- **Test with zoom and large text.** Users who increase their font size benefit from fields that grow with content, but check that nothing overlaps at 200 percent zoom.
- **Test with a screen reader.** Growth does not change how the field is announced, but it is always worth confirming that labels, errors and hints are read in a sensible order.

## Common Mistakes to Avoid

1. **Forgetting the width.** Without a fixed or percentage width, fields may change width as people type, which feels unstable.
2. **No maximum height.** One giant paste and the submit button is three screens away.
3. **Shrinking to nothing.** Always define a minimum size so an empty field is still an obvious target.
4. **Applying it to every input blindly.** Email and phone fields are usually better at a consistent width. Use content sizing where it genuinely helps.
5. **Leaving the resize handle visible.** If the field grows on its own, consider `resize: none` so users are not offered a redundant control. Bear in mind that this removes manual control, so only do it if the automatic growth is working well.

## Measuring the Impact

Small form improvements are easy to test. Before and after the change, compare:

- **Form completion rate:** the percentage of visitors who start the form and submit it.
- **Message length:** do enquiries become more detailed?
- **Time to submit:** a well-designed form should not take longer to fill, even if messages are longer.
- **Mobile versus desktop behaviour:** mobile visitors often benefit most, because screen space is tight.

Tools such as Google Analytics events, Microsoft Clarity session recordings or a simple form-submission counter are enough for a small business. Even a few weeks of data will show whether the change helps.

## A Quick Checklist

- Add `field-sizing: content` to textareas, with `width: 100%`.
- Set `min-height` (about 3 lines) and `max-height` (12 to 15 lines) with `overflow-y: auto`.
- Use it on selects and short inputs only where it improves the layout.
- Wrap in `@supports` for a clean fallback.
- Keep labels, focus styles and contrast intact.
- Test on real phones, in more than one browser.

## Final Thoughts

The best design improvements are often invisible. Visitors will not notice that a textarea grows as they type, but they will notice that the form feels easy and natural, and that is exactly the point. Replacing a script with one line of CSS also makes your site lighter, faster and more robust.

If your current contact form feels stiff or dated, this is a quick upgrade that costs almost nothing to implement and can make a real difference to the number of enquiries you receive.

[Web Design Paphos](https://webdesignpaphos.github.io/) helps businesses in Cyprus build fast, modern websites.
