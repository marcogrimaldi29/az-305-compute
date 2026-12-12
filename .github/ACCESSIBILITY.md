# Accessibility

I want everyone preparing for AZ-305 to be able to read and get around this deep dive, including people who use a keyboard instead of a mouse, a screen reader, screen magnification, high zoom or any other assistive technology. This statement covers what the site does today, how it was last checked, where it still falls short, and how to tell me about a barrier.

> [!NOTE]
> **Target: [WCAG 2.2 Level AA](https://www.w3.org/TR/WCAG22/).** This is the goal that guides the work, not a claim of conformance. I've checked the site against it myself, as described under [Latest Check](#-latest-check). It hasn't been checked by a third party.

---

## ✅ What's in Place

- **Keyboard:** every link and control works from the keyboard and shows a visible focus outline. A **Skip to main content** link comes first on every page, and the links in the closed navigation menu can't take focus. Wide tables and code blocks that scroll sideways can take keyboard focus while they scroll, so you can move through them with the arrow keys, and each one is named after the heading above it.
- **Search:** results appear as you type, the arrow keys move through them and **Enter** opens the selected one. **Tab** moves on past the results instead of stopping on each one. A screen reader announces how many results there are, or that there are none, and which result is selected.
- **Screen readers:** each page declares its language and uses landmarks for the header, navigation, search, main content and footer. The sidebar marks the page you're on, the previous and next page links sit in a labelled navigation region, and the checkboxes in the cheatsheet's checklist are named after their items. Headings follow in order without skipping levels.
- **Images and diagrams:** the site logo and badges have alt text. Each of the 9 Mermaid diagrams has a caption under it that sums up what it shows, and a screen reader announces that caption as the diagram's name.
- **Colour and contrast:** all text, including code highlighting, search results, the search box's placeholder and diagram labels, meets the WCAG AA contrast ratio of 4.5:1 in the site's single dark theme. The lines and arrows in diagrams meet 3:1. Links in running text are underlined, so colour is never the only signal.
- **Zoom and small screens:** the layout reflows down to 320 pixels wide (the equivalent of 400% zoom) without the page scrolling sideways, and the sidebar folds into a menu.
- **Print:** printing leaves out the sidebar, the search bar at the top, and the previous/next, **Back to Home** and **Back to top** buttons.

## 🔍 Latest Check

**December 10, 2026.** This is the first check of the site against the target.

I checked all ten pages with [axe-core](https://github.com/dequelabs/axe-core) 4.14.1 against the WCAG 2.0, 2.1 and 2.2 Level A and AA rules and axe's best-practice rules, at desktop width (1,280 pixels) and at 320 pixels. I loaded each page fresh and waited for every diagram to draw before scanning it. The site has only a dark theme and saves no preferences, so that's the one theme checked. I also ran axe on the open navigation menu at 320 pixels, and on search at both widths, with results showing after moving through them with **Arrow Down**, and with no results.

axe can't measure text on gradients, inside diagrams or in generated content, and it marks some text as "needs review", so I treated all of that as unchecked and measured it against its real background myself: the home page's **Start Studying** button and the footer callouts and buttons at 320, 768, 1,024, 1,280 and 1,600 pixels, the sidebar links, the bullets in the exam-caveat boxes, the search results and the search box's placeholder, and the labels and lines in every diagram. By hand, I also pressed **Tab** through every stop on the cheatsheet page at 1,280 pixels and on the feature comparison page at 320 pixels, pressed **Shift+Tab** from the top of a page, and checked the focus outlines, that nothing hidden takes focus, keyboard access to search and to tables that scroll sideways, reflow at 320 pixels, heading order, landmarks and alt text.

It found these WCAG failures:

- **Contrast (1.4.3):** the **Start Studying** button's text on its blue gradient (3.06:1), the page name above each search result (2.35:1), the search box's placeholder (2.93:1 with search open), and the labels in the compute spectrum diagram on the feature comparison page (1.26:1 to 1.46:1)
- **Non-text contrast (1.4.11):** the lines and arrowheads in 8 of the 9 diagrams, at 1.19:1 against the page
- **Status messages (4.1.3):** the number of search results, and **No results found**, weren't announced to screen readers

It also found these best-practice issues: the bullets in the exam-caveat boxes were just under 4.5:1, the diagrams had no accessible name, each search result was a separate **Tab** stop and the one selected with the arrow keys wasn't exposed to screen readers, and the sidebar didn't tell screen readers which page you're on.

All of them were fixed. A re-check of a local build of the site, covering the same pages, widths and states, found no violations. Every measured text now reaches at least 4.5:1, and the diagram lines reach 3.8:1.

Automated tools catch only part of what matters, so treat this as a self-assessment, not a guarantee.

## 💻 Supported Environments

The site is built for current versions of Microsoft Edge, Google Chrome, Mozilla Firefox and Apple Safari, on desktop and mobile. If something doesn't work with NVDA, JAWS, Narrator, VoiceOver, TalkBack or another assistive technology, treat it as a bug and report it.

## ⚠️ Known Limitations

- **Not yet tested by a screen-reader user.** The checks above are automated or done by keyboard. Nobody has yet worked through the notes with NVDA, JAWS or VoiceOver.
- **No automated check runs when the site is built,** so a later change could introduce a problem that stays until the next manual check.
- **Diagrams are drawn as images.** A screen reader gets each diagram's name from its caption, plus the explanation in the text around it, but it may not be able to follow the diagram's structure box by box. On narrow screens, diagrams shrink to fit, so their labels get small; zooming in helps.
- **Wide tables scroll sideways** on narrow screens rather than shrinking the text. You can scroll them with the keyboard, but it can still be awkward with a screen magnifier.
- **Dark theme only.** There's no light theme or theme switch. If you need dark text on a light background, your browser's reader view or your operating system's contrast settings are the way for now.
- **English only.** The notes follow the English version of the exam and Microsoft's English documentation.

## 🐞 Reporting a Barrier

If something gets in your way, please [open an issue](https://github.com/marcogrimaldi29/az-305-compute/issues/new?template=ISSUE_TEMPLATE.md), choose **Site bug** (or **Device issue** if it only happens on one device), and start the title with **"Accessibility:"**.

It helps to include:

- What you were trying to do, and what got in the way
- A link to the page or section
- Your device, operating system and browser
- Any assistive technology you use, with its version if you know it
- A screenshot or recording, only if you're comfortable sharing one

You never need to share anything about your own functional diversity, only what went wrong. If you can't use GitHub, send me a private message on [LinkedIn](https://www.linkedin.com/in/marco-grimaldi29/) instead, starting it with **"Accessibility: AZ-305 Compute Deep Dive"**.

## 🔄 What Happens Next

Barriers that stop you reading or moving around the notes come first, ahead of other site bugs and content suggestions. I maintain the site on my own, so fixes are best effort, as the [contributing guide](https://github.com/marcogrimaldi29/az-305-compute/blob/main/.github/CONTRIBUTING.md) explains. If a fix will take a while, I'll suggest a workaround on the issue where there is one.

---

*Last reviewed: December 10, 2026.*
