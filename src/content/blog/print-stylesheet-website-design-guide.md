---
title: "Print Stylesheets: Making Your Website Look Good on Paper"
description: "Customers still print quotes, menus, directions and booking confirmations. Learn how a simple print stylesheet makes your pages clean, readable and professional."
author: "Web Design Paphos"
date: "2026-12-31"
category: "Web Design"
readTime: "8 min read"
---

Most business owners never think about what their website looks like when someone presses Ctrl+P. Yet people still print. A customer prints your service price list to compare it with two competitors. A tourist prints a booking confirmation and a map to your office because mobile data is patchy. An accountant prints a quote to attach to a file. A property buyer prints a listing to take on a viewing.

If your site has no print styling, the result is often a mess: a navigation bar eating the top third of the page, a cookie banner covering the text, dark backgrounds that drain a printer cartridge, and a price table sliced in half across two sheets. That is the last impression of your brand some customers will hold in their hands.

The good news is that a print stylesheet is one of the cheapest improvements in web design. A basic version takes under an hour and around 40 lines of CSS. This guide explains what to include, with practical code, so you can brief your designer or do it yourself.

## Why Print Styling Still Matters

Print is a niche use case, but it is a high-intent one. People who print are usually close to a decision or need to act on the information offline. Pages that tend to get printed include:

- Price lists, quotes and package comparisons
- Menus, class timetables and opening hours
- Booking and order confirmations
- Directions, contact details and maps
- Articles, guides, recipes and checklists
- Terms, policies and contracts

There is also an accessibility angle. Some people find paper easier to read, annotate or share with family members who are not online. A page that prints cleanly is simply a more considerate page.

## How Print CSS Works

Browsers let you apply styles only when a page is being printed, using the `@media print` rule. You can place it in your main stylesheet or link a separate file with `media="print"`. As [Smashing Magazine's guide to print stylesheets](https://www.smashingmagazine.com/2018/05/print-stylesheets-in-2018) points out, a separate file adds one extra request, while keeping the rules inline keeps related styles together. For a small business site, an `@media print` block at the end of your main CSS is the simplest choice.

```css
@media print {
  /* print-only rules go here */
}
```

### Testing Without Wasting Paper

You do not need to print anything to test. In Chrome DevTools, open the Rendering panel and set "Emulate CSS media type" to print. You can then edit and inspect live. Also use the browser's print preview (Ctrl+P or Cmd+P) to check page breaks and margins, and save as PDF to see the final result.

## Step 1: Remove What Does Not Belong on Paper

Paper cannot click, scroll or play video. Anything interactive is clutter. Typical elements to hide:

- Header navigation, mega menus and sticky bars
- Footers with link columns (keep the address and phone number)
- Cookie banners, popups, chat widgets and announcement bars
- Sidebars, related posts and social share buttons
- Background videos, carousels and decorative animations
- Forms and newsletter signups

```css
@media print {
  nav, .site-header, .site-footer .links,
  .cookie-banner, .chat-widget, .announcement-bar,
  .sidebar, .share-buttons, form, video {
    display: none !important;
  }
}
```

Use your own class names, of course. A practical tip: add a utility class such as `.no-print` and apply it to any element you want hidden on paper. That makes it easy for editors to control without touching code.

## Step 2: Reset Colours and Backgrounds

Browsers often strip background colours to save ink, but this is inconsistent, and it can leave white text on a white page. Be explicit.

```css
@media print {
  body {
    background: #fff;
    color: #000;
  }
  a {
    color: #000;
  }
}
```

Black text on white paper gives the strongest contrast and the lowest ink cost. If a brand colour matters, keep it for headings or thin borders only. Avoid full-bleed colour blocks and dark hero sections. If a section genuinely needs its background colour to carry meaning, such as a coloured price badge, use `print-color-adjust: exact;` on that element to ask the browser to keep it.

## Step 3: Set Sensible Page Size and Margins

The `@page` rule controls the paper itself. For Cyprus and the rest of Europe, A4 is the standard.

```css
@page {
  size: A4;
  margin: 18mm;
}
```

Margins of 15 to 20 mm are comfortable and stay inside the safe printable area of almost every office printer. Without a margin rule, some browsers fall back to defaults that look cramped or inconsistent.

## Step 4: Adjust Typography for Reading on Paper

Screen type sizes are measured in pixels and rems, and print is more at home in points. A good body size on paper is 11 to 12pt with a line height around 1.4 to 1.5.

```css
@media print {
  body {
    font-size: 11.5pt;
    line-height: 1.45;
    font-family: Georgia, "Times New Roman", serif;
  }
  h1 { font-size: 22pt; }
  h2 { font-size: 16pt; }
  h3 { font-size: 13pt; }
}
```

Serif fonts often read better on paper, but this is a taste decision. If your brand uses a specific web font, you can keep it. Just make sure it is loaded, since print uses the same fonts as the screen. Our guide to [web font loading](/blog/web-font-loading-performance-guide) covers that side.

Remove fixed widths too. A layout built for a 1200px desktop should become a single full-width column:

```css
@media print {
  main, .container, article {
    width: 100% !important;
    max-width: none !important;
    margin: 0 !important;
    padding: 0 !important;
    float: none !important;
  }
}
```

## Step 5: Control Page Breaks

This is where print styling shows real craft. The CSS Fragmentation module gives you `break-inside`, `break-before` and `break-after`, and the older `orphans` and `widows` properties set the minimum number of lines left at the bottom or top of a page, with a default of 2.

```css
@media print {
  h2, h3 {
    break-after: avoid;
  }
  table, figure, blockquote, .card, .price-box {
    break-inside: avoid;
  }
  p {
    orphans: 3;
    widows: 3;
  }
  thead {
    display: table-header-group;
  }
}
```

What this achieves:

- A heading never sits alone at the bottom of a page, cut off from its paragraph.
- Pricing cards, quotes and images are not sliced in half.
- Paragraphs do not leave a single stranded line.
- Long tables repeat their header row on every page.

Be careful not to apply `break-inside: avoid` to very tall containers, such as an entire article wrapper. The browser cannot honour it and may behave unpredictably.

## Step 6: Show Link Addresses and Useful Details

On screen a link is clickable. On paper, the underlined words are meaningless unless the reader can see where they go. A classic trick is to print the URL after each link.

```css
@media print {
  main a[href^="http"]::after {
    content: " (" attr(href) ")";
    font-size: 0.85em;
    word-break: break-all;
  }
  a[href^="#"]::after,
  a[href^="javascript"]::after {
    content: "";
  }
}
```

Limit this to the main content area. Printing the URL after every footer and menu link would be noisy, and you have already hidden those anyway. For phone numbers and emails, also consider showing them on paper even if on screen they are buried in a button. A "Call us" button that disappears on print leaves the reader with nothing to dial.

A neat refinement is a print-only block, hidden on screen, that appears at the top or bottom of the printout with your logo, business name, address, phone and the page URL.

```css
.print-only { display: none; }
@media print {
  .print-only { display: block; }
}
```

## Step 7: Handle Images and Logos

Images should scale to the page and never overflow.

```css
@media print {
  img {
    max-width: 100% !important;
    height: auto;
    break-inside: avoid;
  }
}
```

Two further points. First, lazy-loaded images may not be loaded when the user prints without scrolling. Test this, and if needed, make sure images load eagerly on pages that are commonly printed. Second, a transparent logo designed for a dark header can disappear on white paper. Provide a dark version of your logo for the print block.

## Pages Worth Prioritising

You do not need to polish every page. Start with the ones people actually print, in this order:

1. **Price and package pages.** Keep tables intact, with clear totals.
2. **Contact and location pages.** Show the address, phone, hours and a static map image rather than an interactive embed, which usually prints blank.
3. **Booking and order confirmations.** These are the most printed pages of all. Include the reference number, date, and your contact details.
4. **Blog posts and guides.** Clean headings, no sidebar, URLs for referenced links.
5. **Menus and timetables.** Single column or a tidy two columns, with no background images.

For hotels, restaurants and tour operators in Cyprus, a printable confirmation with clear directions can reduce phone calls from guests who cannot find you.

## A Starter Print Stylesheet

Here is a compact version you can adapt:

```css
@page { size: A4; margin: 18mm; }

@media print {
  body { background: #fff; color: #000; font: 11.5pt/1.45 Georgia, serif; }
  nav, header .menu, footer .links, .cookie-banner, .chat-widget,
  .sidebar, .share-buttons, form, video, .no-print { display: none !important; }
  main, article { width: 100% !important; max-width: none !important; margin: 0 !important; }
  a { color: #000; text-decoration: underline; }
  main a[href^="http"]::after { content: " (" attr(href) ")"; font-size: .85em; }
  h2, h3 { break-after: avoid; }
  table, figure, blockquote, .card { break-inside: avoid; }
  p { orphans: 3; widows: 3; }
  img { max-width: 100% !important; }
  .print-only { display: block; }
}
```

## Common Mistakes to Avoid

- **Hiding too much.** Do not remove the phone number, address or prices.
- **Forgetting dark mode.** If your site supports dark mode, make sure the print rules force white backgrounds, otherwise the printout may inherit dark colours.
- **Relying on `!important` everywhere.** It works as a blunt tool, but heavy use becomes hard to maintain.
- **Never testing.** Open print preview on your five most important pages. It takes ten minutes.
- **Embedding maps and iframes.** They usually print as empty boxes. Replace them with a static image or text address for print.

## When CSS Is Not Enough

Print CSS is perfect for everyday pages. For complex documents such as branded quotes, invoices or certificates, a dedicated PDF generator is more reliable than browser printing. Offer a "Download PDF" button on those pages, and keep print CSS as the fallback for everything else. For deeper reference, the [MDN guide to printing](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_media_queries/Printing) is an excellent resource.

## Final Thoughts

A print stylesheet will not appear in your analytics dashboard, but it quietly signals care. The customer who prints your quote and finds it clean, branded and complete is more likely to call you than the one who prints a cluttered page with half the content missing. Start with your price, contact and confirmation pages, test in print preview, and expand from there.

[Web Design Paphos](https://webdesignpaphos.github.io/) helps businesses in Cyprus build fast, modern websites.
