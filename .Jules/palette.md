## 2024-06-20 - Navigation and Contrast Enhancements

**Learning:** When building simple HTML sites, ensuring navigation `<nav>` has a descriptive `aria-label` like "Main Navigation" and marking the active state with `aria-current="page"` are key for screen readers to properly orient the user. In addition, providing a distinct `:focus-visible` state is critical for keyboard accessibility as native browser focuses can sometimes be obscured. Furthermore, light text on a light background, like `#aaa` text on an `#ffffff` background in footers, often falls below WCAG contrast ratio requirements and should be darkened (e.g. to `#595959`) for optimal readability.

**Action:** Whenever working on a static HTML project, explicitly add focus styles to navigation items, verify contrast levels manually or with linters for textual content like footers, and utilize semantic HTML tags (`<main>`, `<nav>`) coupled with descriptive ARIA attributes.
