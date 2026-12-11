# Framework Critique

## Problem 1: Missing Navigation Component

**Observation:** The framework styles lists and links individually, but does not provide a reusable navigation component that arranges navigation links horizontally.

**Impact:** The header navigation may appear as a vertically stacked bulleted list instead of a clean navigation bar.

**Fix:** Create a reusable navigation component with flexbox, spacing, and responsive wrapping.

**Category:** Framework

---

## Problem 2: Card Content Lacks Consistent Padding

**Observation:** The `.ember-card` component styles the card container, but its content padding is provided through separate classes such as `.ember-card__body`. The event cards do not currently use these inner component classes.

**Impact:** Card headings, descriptions, and buttons may appear too close to the card edges.

**Fix:** Add the appropriate card body wrapper and component classes to the event card HTML.

**Category:** Site

---

## Problem 3: Location Notice Does Not Use the Alert Component

**Observation:** The location change notice is written as a regular paragraph without the `.ember-alert` component classes.

**Impact:** The important location update does not stand out visually from ordinary paragraph text.

**Fix:** Apply `.ember-alert` and `.ember-alert--warning` to the location notice.

**Category:** Site

---

## Problem 4: Event Cards Lack a Responsive Grid

**Observation:** The three event cards are placed directly inside the Upcoming Events section without a defined grid layout.

**Impact:** The cards do not automatically arrange themselves into one column on phones and three columns on wider screens.

**Fix:** Use CSS Grid in `site.css` to create a responsive event layout.

**Category:** Site

---

## Problem 5: Table Scrolling Needs Better Mobile Usability

**Observation:** The framework makes tables horizontally scrollable using `overflow-x: auto`, but does not provide a visible scrolling indicator or a dedicated, keyboard-accessible scrolling wrapper.

**Impact:** Mobile and keyboard users may not immediately realize that additional table content is available horizontally.

**Fix:** Wrap the table in a responsive container and provide an accessible scrolling experience.

**Category:** Site

---

## Problem 6: Newsletter Widget Does Not Match the Framework

**Observation:** The MailBlast widget uses its own styling, including different fonts, colors, borders, and button appearance.

**Impact:** The newsletter section looks visually disconnected from the rest of the website.

**Fix:** Override the widget's styling in `site.css` using the website's design tokens and appropriate component styling. Leave the vendor stylesheet unchanged.

**Category:** Site

---

## Problem 7: Duplicate Component and Utility Definitions

**Observation:** Several framework selectors, including `.ember-badge`, `.ember-badge--accent`, `.ember-text-muted`, and `.ember-mt-lg`, are defined multiple times.

**Impact:** Duplicate declarations make the framework harder to maintain and understand because later definitions can override earlier ones.

**Fix:** Consolidate duplicate component and utility definitions into one consistent rule for each selector.

**Category:** Framework