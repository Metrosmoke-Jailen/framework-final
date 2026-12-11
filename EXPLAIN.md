# EXPLAIN.md

# Part 2: Framework Fixes

The framework provides reusable components and styles that can be used across different pages.

1. **Reusable Card Component**
   - The `.ember-card` component provides a consistent layout, background, border, border radius, and shadow.
   - The `.ember-card--elevated` variant adds visual elevation.
   - This makes it easier to create consistent cards without writing the same styles for every page.

2. **Responsive Image Styling**
   - The framework includes responsive image rules using `max-width: 100%` and `height: auto`.
   - This helps images fit inside their containers instead of overflowing on smaller screens.
   - The rules are reusable because responsive images are useful across many different websites.

3. **Visible Focus States**
   - The framework includes `:focus-visible` styling for interactive elements such as buttons, links, and form controls.
   - This makes keyboard navigation easier by showing users which element currently has focus.
   - It also improves accessibility across pages that use the framework.

These fixes belong in the framework because they solve general styling and usability problems that could appear on many different websites.

---

# Part 3: Going Beyond the Framework

## Task A: Brand Color

**Technique: Design tokens and the overrides layer**

I changed the framework's color tokens in `site.css` to use Fixit's required brand color:

`oklch(0.68 0.16 50)`

I updated `--accent-500` and `--accent-600`, along with semantic color tokens such as `--color-accent`, `--color-on-accent`, and `--color-focus`.

I used design tokens because they allow the brand color to be changed in one place instead of manually changing every component. Components that use these tokens can inherit the updated theme.

I also used darker colors for text and focus indicators where needed, because the orange brand color does not provide enough contrast for every text and background combination.

## Task B: Event Grid

**Technique: CSS Grid, media queries, and the overrides layer**

I used CSS Grid in `site.css` to organize the three event cards.

The grid uses one column by default, which works better on smaller screens. At a viewport width of 760px and above, the layout changes to three equal columns.

I used `minmax(0, 1fr)` so the columns can shrink within the available space instead of forcing the page to become wider than the screen.

I also used `min-width: 0` on the cards to help prevent their contents from causing horizontal overflow.

This belongs in `site.css` because the three-column event layout is specific to the Fixit Repair Café website, rather than a layout that every framework user would need.

## Task C: MailBlast Newsletter Widget

**Technique: Cascade layers, specific selectors, and the overrides layer**

I styled the MailBlast widget in `site.css` using its existing class names, including `.mb-widget`, `.mb-title`, `.mb-text`, `.mb-label`, `.mb-input`, and `.mb-button`.

I updated its typography, colors, borders, spacing, and border radius so it fits the Fixit design.

I also added `:focus-visible` styling to the email input and subscribe button. This gives keyboard users a visible indicator when they navigate to those controls.

I did not edit `vendor/mailblast-widget.css` because it is an external vendor stylesheet and should remain unchanged.

### Did the widget's CSS beat the framework's CSS at first?

Yes. The MailBlast stylesheet initially had an advantage because its normal CSS rules were unlayered, while my site-specific rules were inside the named `overrides` layer.

In the CSS cascade, normal unlayered author styles take priority over normal author styles inside named layers. This means that even if my `site.css` stylesheet was loaded after the vendor stylesheet, the vendor's unlayered rules could still win.

To fix this, the vendor stylesheet can be placed in its own lower-priority cascade layer:

```css
@import url("vendor/mailblast-widget.css") layer(vendor);

@layer vendor, overrides;
```

The vendor stylesheet is then placed in the `vendor` layer, while my site-specific styles remain in the higher-priority `overrides` layer.

This allows my widget styles to override the vendor's default styles without modifying the vendor file.

## Additional Challenge: Sold-Out Event

**Technique: The `:has()` pseudo-class, attribute selectors, and visual styling**

I used the `:has(button:disabled)` selector to identify the event card containing a disabled button.

This lets the card receive a different background and a dashed border when its button is disabled.

I also styled the disabled button separately using `button:disabled`.

The striped background, dashed border, and disabled button communicate that the event is unavailable without relying on color alone.

This is useful because users should be able to recognize the sold-out state even if they have difficulty distinguishing colors.

---

# Part 4: Where Each Fix Belongs

## Framework Fix: Reusable Card Component

The reusable `.ember-card` component belongs in `framework.css` because cards are common interface elements that can be used on many different websites.

The framework provides the shared structure and appearance, while individual websites can customize the card when necessary.

## Site-Specific Fix: Responsive Event Grid

The responsive event grid belongs in `site.css` because its layout is specific to the Fixit Repair Café's Upcoming Events section.

Other websites using the framework might need a different number of columns, spacing, or layout behavior. Keeping this styling in `site.css` prevents the framework from becoming unnecessarily specific to one website.

---

# Conclusion

This project demonstrates how a CSS framework can provide reusable components, design tokens, utilities, and consistent styling while still allowing individual websites to have their own visual identity.

I used the framework for reusable interface elements and placed the Fixit-specific layout, branding, and newsletter customizations in `site.css`.

The cascade layers also made it possible to manage third-party CSS without editing the vendor stylesheet.