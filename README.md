# ACS 3320 Final Assessment: Style a Page With Your Framework

Fixit Repair Café needs a website. The HTML is written, but it has no styles. Your job: **style it with your own CSS framework**, then handle the things your framework doesn't cover.

This is the real-world test from the CSS Framework assignment. Can a developer use your framework on a page they didn't write?

**Time:** 4:00–6:45 PM. Submit by **6:45 PM**.

**At 6:00 PM, move on to Part 4**, even if Part 3 isn't finished. Partial work gets partial credit, and a missing explanation can't.

## Rules

- **Allowed:** your own notes and repos, the course lessons, the Design Formulas cheat sheet, MDN, browser DevTools, WAVE, and contrast checkers.
- **Not allowed:** AI tools of any kind. Turn off Copilot and other AI in your editor before you start, and ignore AI answers in search results.
- **HTML:** you may add classes and attributes, wrap elements in a `<div>` (for example, to give a card a body), and change the `<link>` tags in the `<head>`. Don't change the text.
- **Don't edit** `vendor/mailblast-widget.css`. It belongs to another company.

## Setup (10 min)

1. Unzip this folder and open it in VS Code.
2. Make it a Git repo, and push it to a new **public** GitHub repo named `acs-3320-final`.
3. Copy **your framework's CSS file** into this folder, and change the first `<link>` in `index.html` to point to it.
4. Open `index.html` with **Live Server**.
5. Create `CRITIQUE.md` and `EXPLAIN.md` in this folder.
6. Commit and push.

**Commit and push at the end of each part.** If something goes wrong, your work is saved.

## Part 1: Critique your framework (25 min)

**Before you add any classes**, look at the page with only your framework linked. Check it at **320px** and **1280px**, and Tab through it.

In `CRITIQUE.md`, write **at least 6** problems as **Observation → Impact → Fix**. Use the 7 passes. Include problems your framework caused or didn't handle, for example an element it doesn't style, a focus state that's missing, or a table that overflows.

For each problem, say where the fix belongs:

- **Framework:** it would happen on any page, so fix it in your framework file.
- **Site:** it's only about this page, so fix it in `site.css`.

## Part 2: Use your components (45 min)

Add your framework's classes to the HTML. Use at least:

- [ ] **Buttons:** "Book a repair" is the primary action, and "Become a fixer" is secondary. Style "Book a spot" and "Sign me up" too.
- [ ] **Cards:** each event in "Upcoming events"
- [ ] **Alert:** the location change notice
- [ ] **Your optional component**, wherever it fits: navbar, accordion, table variant, form group, badge, or progress bar
- [ ] **Two of your utilities**

Fix your **3 most important Framework problems** from Part 1 in your framework file, and list each change in `EXPLAIN.md`. Don't fix the rest today. In `CRITIQUE.md`, mark them **not fixed**.

**Done when:** the page looks like it was designed with your framework, and nothing uses browser default styling.

## Part 3: Go beyond your framework (60 min)

Put all of this in **`site.css`**, not in your framework file. Your framework's `overrides` layer exists for this kind of work: use it where you can.

### Task A: Brand color

Fixit's brand color is **`oklch(0.68 0.16 50)`**, a warm orange. Re-theme the whole page with it, by changing **tokens only**.

- [ ] Buttons, links, and focus rings use the brand color, or a shade of it.
- [ ] Every text and background pair still passes **WCAG AA**. Check them, because the brand color alone might not.

### Task B: Event grid

- [ ] The three event cards sit in **one column on phones** and **three columns on wide screens**.
- [ ] No horizontal scroll from 320px to 1440px.

### Task C: The newsletter widget

The MailBlast widget at the bottom brings its own CSS, and it doesn't match.

- [ ] Make it match Fixit: your fonts, the brand color, your radius, and a visible focus style.
- [ ] Don't edit `vendor/mailblast-widget.css`.

### Stretch challenges

Only if Tasks A–C are done.

- [ ] **Sold out:** the Bike Tune-Up Day is full. Make its card clearly look **unavailable**, in a way that doesn't rely on color alone, and make the disabled "Sold out" button look disabled.
- [ ] **Dark hero:** make the first section a dark banner, by redefining **role tokens** for that section only. The buttons inside it must still pass AA.

## Part 4: Explain (15 min)

In `EXPLAIN.md`:

1. **For each task in Part 3:** which technique did you use (tokens, the `overrides` layer, a component variant, a utility, a more specific selector, or something else), and why that one?
2. **Task C:** did the widget's CSS beat your framework's at first? Explain why, using what you know about cascade layers.
3. **One decision:** name one fix you put in your framework and one you put in `site.css`. Why does each belong where you put it?

## Submit

By **6:45 PM**:

1. Check that your repo contains your framework file, `site.css`, `index.html`, `CRITIQUE.md`, and `EXPLAIN.md`.
2. Commit and push.
3. Open your repo on GitHub and check that your last commit is there.
4. Submit the link to your repo.

Commits after 6:45 PM won't be graded.

## Rubric

| **Criteria** | **Does Not Meet** | **Meets Expectations** | **Exceeds Expectations** | **Points** |
|:--|:--|:--|:--|:--:|
| **Critique** | Fewer than 6 problems, or vague. | 6+ problems in O → I → F format, each marked Framework or Site. | Precise and measured; the Framework fixes would help on any page. | /10 |
| **Using the Framework** | Few components used, or many browser defaults remain. | Buttons, cards, alert, an optional component, and two utilities used correctly. Framework fixes are listed. | The page looks designed, with consistent hierarchy and spacing. | /10 |
| **Going Beyond the Framework** | Tasks missing, or done by editing the framework or vendor file. | Tasks A–C work, in `site.css`, with tokens used where possible. | Clean, minimal overrides, and at least one stretch challenge done. | /15 |
| **Accessibility & Responsive** | Contrast failures, missing focus, or the layout breaks. | AA contrast with the brand color, visible focus everywhere, works 320–1440px. | The widget is fully accessible, with careful color choices throughout. | /10 |
| **Explanation** | Missing or unclear. | Explains each technique and why the widget won, using course vocabulary. | Clear, concise reasoning about where each fix belongs. | /5 |

**Total: /50**
