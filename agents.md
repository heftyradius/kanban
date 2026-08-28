# Kanban — project brief

## Business requirements

Build an MVP of a Kanban-style project management web app.

Start simple and stay simple:

- **One board.** Not multiple boards, not a board switcher.
- **Five columns**, fixed in number, but the user can rename any of them.
- A card has a **title** and a **description**. Nothing else.
- **Drag and drop** a card between columns, and reorder cards within a column.
- Add a card. Delete a card.
- Nothing beyond that. No archive, no search, no filters, no labels, no due
  dates, no attachments, no comments.
- The board **opens with dummy data** already in it, so it looks alive on first
  load.

The priority is a **slick, professional, genuinely good-looking interface** over
a small set of features. A viewer should want to use it.

## Technical details

- A **Next.js** app, in a subdirectory called `frontend`.
- **No persistence.** State lives in memory. A page reload may reset the board.
- **No accounts, no login, no authentication.**
- Use popular, well-maintained libraries. Prefer the obvious choice over the
  clever one.
- Keep the implementation as simple as the requirements allow.

## Colour scheme

Optional. Use this palette, or replace it with your own, or delete this section
and let the agent choose.

- Background: near-black, `#070707`
- Text: warm off-white, `#f4f1ea`
- Accent: amber, `#f5c518`
- Secondary accent: blue, `#3b82f6`
- Alert: red, `#e53935`

## Strategy

1. Write a plan first, broken into phases, with **success criteria for each
   phase** that can be checked off.
2. Include project scaffolding and **unit tests** as part of the plan.
3. Execute the plan phase by phase.
4. Then do **integration testing** in a real browser — Playwright or equivalent —
   and fix what it finds.
5. Treat the task as complete only when the MVP is built, tested, the dev server
   is running, and it is ready for a person to use.

## Coding standards

1. **Use current library versions and write idiomatic code as of today.**
2. **Keep it simple. Never over-engineer.** No speculative abstraction, no
   defensive code guarding against things that cannot happen, no features that
   were not asked for. If a simpler version works, ship the simpler version.
3. **Be concise.** Keep the readme short. Comment only where the code is not
   self-evident. IMPORTANT: never use emojis, anywhere — not in the interface,
   not in commit messages, not in log output.

## Working agreement

- If you have tried the same fix twice and it still fails, stop and explain what
  you tried rather than attempting a third approach.
- Prefer adding to an existing file over creating a new one.
- Let errors fail loudly. Do not wrap code in error handling that swallows the
  problem.
