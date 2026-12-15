---
name: generate-overview
description: Generates an overview page of a prototype, app or design - one HTML page showing all of its screens and their states - and the recurring components shared between those states. Use ONLY when the user invokes /generate-overview or explicitly asks for an overview page. Never run it on your own initiative, as a side step of another task, or because a prototype was just built or changed.
---

# Generate overview

Builds one self-contained HTML page that shows every screen state side by side, then a section of the components that recur across those states.

Run this only when the user invoked it or explicitly asked for an overview page. Do not start it on your own.

If the source isn't clear (a prototype URL, a Storybook, the running app, a Figma file), ask for it before starting. In this repo the default source is the local HTML prototype itself.

## Step 0 - the level

Some repos hold several prototypes: sub-prototypes in their own folders, each with its own pages. Before walking anything, ask the user at which level to build the overview.

- Look at the repo first: list the HTML pages and the folders that hold their own set of pages (for example a folder with its own `index.html`). Ignore `ds/`, `assets/` and other non-prototype folders.
- Ask with AskUserQuestion, offering the levels that actually exist, for example:
  - **Whole repo** - every prototype, grouped by prototype, then by screen.
  - **One sub-prototype** - name each one found as its own option (up to the question's limit; the user can type another).
  - **One flow or screen** - only the screens the user names.
- If the repo has a single prototype and no sub-prototypes, still confirm: whole prototype, or a specific flow/screen.
- Use the chosen level as the scope for every step below, and put it in the overview's title (e.g. "Checkout prototype - overview").

## Step 1 - the states

> create an overview page - showing all the screens states in one page.

- Walk every screen in scope and every state it can be in: default, hover/focus, open menus and panels, loading, empty, no results, errors, and each role or permission variant. Look for state switches the source offers (query params, QA settings, story args, toggles in `app.js` / `data.js`) instead of guessing.
- Screenshot each state with Playwright, at a size that shows the whole screen. Local pages open directly with `file://`.
- Generate the page with a small script (e.g. `build-overview.mjs <screenshots-dir> <out.html>`) that embeds the screenshots as base64, so the HTML is one file that can be copied or shared.
- Group the states by screen (and by sub-prototype first, when the scope is the whole repo). For each state show its title, a one-line note of what it shows, and how to reach it (e.g. the prototype link with its query).
- Keep the script and screenshots in the scratchpad; give the user the full path to the HTML.

## Step 2 - the shared components

> scan the states, and identify recurring elements in them. for example - the loading skeleton, the avatars grid. exclude common components like tabs and buttons. add a section in the html overview of these shared components.

- Compare the states and list the elements that appear in more than one screen or state.
- Leave out the design system's common components (tabs, buttons, inputs, menus, modals) - only the product-specific ones count. In this repo, anything documented in `ds/DS-GUIDE.md` is a DS component; prototype-only sections in `app.css` (marked "DS candidate") are good candidates.
- For each shared component add a card to a new section of the overview: its name, a cropped screenshot, and the screens and states it appears in.
- Rebuild the HTML with the new section.
