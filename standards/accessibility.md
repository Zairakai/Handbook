# Accessibility Standards

> **[Handbook][handbook]** › **[Coding Standards][standards]** › Accessibility

The rules that make what we build usable by everyone, with a keyboard, a screen reader, a zoom or a reduced-motion setting. They apply to the Vue and Blade components, and to every page of an application. The references are the Web Content Accessibility Guidelines ([WCAG][wcag]) and the [WAI-ARIA][wai-aria] practices.

---

## The platform first

- **Use the native element** before building one: `button` for an action, `a` for a link, `dialog` for a modal, `details` for a disclosure, `progress` for a progress, a real form control for a field. It brings the role, the keyboard and the focus for free.
- A script is a **fallback** for a browser that lacks the native feature, not the first choice. The Vue components follow this rule: native `dialog`, the Popover API, `details`, `progress` and `search`, with a script when the browser needs one.
- **ARIA only when HTML cannot say it**. A wrong role is worse than none.

---

## Every control has a name

- A field has a **visible label** tied to it (`label` and `for`). When there is no visible text, the control has an `aria-label`, or an `aria-labelledby` that points at the text.
- A help text or an error is tied to its field with `aria-describedby`, and a required field says it (`required`, `aria-required`).
- An **icon alone** has a text alternative; an icon next to a text is **decorative** and is hidden from assistive technologies (`aria-hidden="true"`).
- An image has an `alt` text. A purely decorative image has an empty one (`alt=""`).

---

## States are announced

- The current page, step or tab is marked (`aria-current`).
- A change that the user must hear without moving the focus (a toast, an error, a result) is in a live region (`aria-live`).
- A component that opens and closes says so (the native element does it; a custom one sets `aria-expanded`).

---

## Keyboard and focus

- Everything that can be done with a pointer can be done with the **keyboard**, in a logical order, with no keyboard trap.
- The **focus is always visible**. A component that ships no style (the Vue components) never hides it, and an application that styles it keeps an outline.
- A modal moves the focus in, keeps it inside, and gives it back to its opener when it closes. The native `dialog` does it.

---

## Motion and colour

- An animation, a carousel or an autoplay respects `prefers-reduced-motion`: it stops or shortens.
- **Colour is never the only signal**: an error also has a text or an icon with a text alternative. The text has enough contrast with its background (see WCAG).
- The page stays usable at 200 % zoom and on a narrow screen.

---

## Check it

An automated checker (axe, Lighthouse) finds a part of the problems and never all of them. Before a merge request that adds or changes a component, also:

1. use it with the **keyboard only**: reach it, operate it, leave it;
2. look at the **focus** on each step;
3. read it once with a **screen reader**, or at least read its accessible names in the developer tools;
4. zoom to 200 % and set the system to reduced motion.

A defect of accessibility is a bug: label it `Kind::Bug` and `Area::Accessibility` (see [Tickets][tickets]).

---

**[Back to Coding Standards][standards]**

[handbook]: ../README.md
[standards]: ./README.md
[tickets]: ../policies/tickets.md
[wcag]: https://www.w3.org/TR/WCAG22/
[wai-aria]: https://www.w3.org/WAI/ARIA/apg/
