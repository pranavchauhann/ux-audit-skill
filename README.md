# UX Audit by Pranav Chauhan

A skill for Claude Code, Codex and Cursor that reviews a website or app like a senior UX designer, ranks the problems and suggests fixes you can check.

[![UX Audit by Pranav Chauhan](cover.jpg)](https://www.pranavchauhan.in/store/ux-audit.html)

**[Get it](https://www.pranavchauhan.in/store/ux-audit.html)** · [Setup guide](https://www.pranavchauhan.in/docs/ux-audit.html) · [All guides](https://www.pranavchauhan.in/docs.html)

**Price:** ₹49, one-time.

## The problem

General feedback like “make it cleaner” leaves developers without a specific issue to fix or a way to verify the change.

## How it works

The assistant first learns the product, its users, design system and flows, then reviews UI, navigation and responsiveness, ranks the issues and explains each fix, implementing changes only when you ask.

## What you get

- UX Audit skill (SKILL.md): a seven-step audit for Claude Code, Codex and Cursor
- 65-point checklist covering forms, navigation, accessibility, mobile and trust, each with a way to test it
- Report template with severity and effort ranking
- A finished sample audit of a sign-up form
- Contrast checker script (Python, nothing to install)
- Setup guide with install paths for each assistant

## Example

```text
FINDING 2 / S2 MAJOR / EFFORT S
One invalid field clears the whole form

WHERE
src/SignUp.jsx:41

EVIDENCE
Submitted the email "asha@".
All five fields were emptied.

FIX
Remove the reset. Show the error under
the email field and move focus there.

CHECK
Submit with "asha@" again. The other
four values remain.
```

## Free: 20 checks you can do by hand

Pick one page or one flow, such as sign-up. Use your phone, your keyboard and five deliberate mistakes.

**Purpose**
1. Read only what is visible without scrolling. Can you finish "A ___ comes here to ___"?
2. Count the strongest buttons on the first screen. More than one means they compete.
3. For every number or promise, find the proof next to it.

**Navigation**

4. Can you tell which page you are on from the menu and the heading?
5. Filter a list, open an item, go back. Is the filter still there?
6. Do the empty search, the 404 page and the success page each offer a next step?

**Forms**

7. Submit the form empty, then with one wrong value. Is the error beside the field, and does it say how to fix it?
8. After that error, is everything else you typed still there?
9. Does every field have a label that stays visible while you type?
10. On a phone, does the right keyboard open for email, phone and numbers?
11. Can you paste a password and a one-time code?
12. Double-click the submit button. Did it send twice?

**Feedback**

13. Slow the network down and click each button. Does something happen at once?
14. Find the loading, empty, error and success state for each list.
15. Does each error say the cause and the next step?

**Reading and reach**

16. Is body text at least 16 px, with contrast of at least 4.5 to 1?
17. Turn the screen grey. Can you still tell errors from normal text?
18. Put the mouse away. Can you use everything with Tab and Enter, and always see where you are?
19. Make the window 320 px wide, then zoom to 200%. Does anything scroll sideways or disappear?
20. Are buttons and icons at least 24 by 24 px, or well apart from each other?

The [full guide](https://www.pranavchauhan.in/docs/ux-audit-checklist.html) shows which checks match a WCAG 2.2 rule. The skill has a 65-point version, a report template and a contrast checker.

## Good for

- Developers polishing an interface before shipping
- Small teams without a dedicated designer
- Reviewing a specific page or user flow

## Not for

- Backend-only work
- Designing a new product from scratch
- Replacing user research or a formal accessibility audit

## Limits

This is a structured review aid. It does not replace user research, assistive-technology testing or a formal accessibility audit.

## Guides

- [Setup guide](https://www.pranavchauhan.in/docs/ux-audit.html)
- [The checklist with WCAG rules](https://www.pranavchauhan.in/docs/ux-audit-checklist.html)
- [Install a Claude Code skill](https://www.pranavchauhan.in/docs/install-claude-code-skill.html)

## Who makes it

UX Audit is made by **Pranav Chauhan**, a software developer in Panipat, Haryana, India. He works at Ohanvi IT Solutions and runs a small [store of AI skills and project kits](https://www.pranavchauhan.in/store.html).

Also by him: [PaperMotion](https://www.pranavchauhan.in/store/paper-motion.html) · [TokenPulse](https://www.pranavchauhan.in/tokenpulse.html) · [WinSysData](https://www.pranavchauhan.in/winsysdata.html).

## About this repository

This page describes the product. The files are in the store, not here. © 2026 Pranav Chauhan. All rights reserved.
