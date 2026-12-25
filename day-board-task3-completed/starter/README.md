# Day Board — Interactive Task Board

**Live demo:** Add your GitHub Pages URL here after publishing.

**GitHub repository:** Add your public repository URL here after creating it.

![Day Board screenshot](screenshot.png)

A responsive, accessible to-do board built with semantic HTML, CSS and plain JavaScript. Tasks are stored in this browser using `localStorage`.

## Features

- Add tasks using the form or Enter; task text is trimmed and limited to 120 characters.
- Edit tasks inline with Enter to save and Escape to cancel.
- Mark tasks as complete or active.
- Delete individual tasks or clear all completed tasks.
- Filter the list by All, Active and Done. The selected filter is stored in the URL hash, so it survives refreshes and browser navigation.
- Persist tasks in `localStorage` as JSON so they remain after a page refresh in the same browser.
- Validate stored data before loading it and show a message if browser storage is unavailable.
- Keyboard-visible focus styles, labelled controls and live status messages for assistive technology.
- Task text is inserted with `textContent`, not interpreted as HTML.

## Run locally

Requires Node.js 20 or newer. No npm packages are required.

```bash
node serve.mjs
```

Open <http://localhost:8080> in your browser.

Run the supplied automated checks:

```bash
node check.mjs
```

## Testing

- `node check.mjs` — all 26 supplied checks pass.
- Manually test adding, editing, completing, deleting and filtering tasks.
- Refresh the page to confirm tasks persist in `localStorage` and the selected filter remains in the URL.
- Test keyboard navigation, Enter to save an edit, and Escape to cancel.

## What I learned

I learned how to keep application data separate from the page, update the DOM safely with `createElement` and `textContent`, and use event delegation to handle actions on a changing task list. I also practised saving and validating JSON in `localStorage`, managing keyboard focus, and using URL hashes to preserve filter state.

## Publish with GitHub Pages

1. Create a **public** GitHub repository and upload the contents of this folder to its root (including `index.html`).
2. Open **Settings → Pages**.
3. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/(root)`, then save.
4. Wait for GitHub Pages to publish, then replace the Live demo and GitHub repository placeholders at the top of this README.
5. Open both links in a private/incognito window before submitting.
