# Todo Card – Stage 0

A single, accessible, responsive **Todo Card** component built with vanilla HTML, CSS, and JavaScript for the HNG Stage 0 task.

## Live Demo

[https://stage-0-nine.vercel.app/](https://stage-0-nine.vercel.app/)

## Features

- Clean, card-based UI with a colored top accent
- Complete/incomplete toggle (strikethrough + status update)
- Priority and status badges
- Due date with a live-updating "time remaining" indicator (updates every minute, supports overdue/soon/upcoming states)
- Tag list
- Edit and Delete action buttons
- Fully responsive (mobile-friendly at ≤480px)
- Accessible: semantic HTML, ARIA labels, focus-visible outlines, `aria-live` for time updates

## Tech Stack

- HTML5
- CSS3 (Flexbox, custom properties, media queries)
- Vanilla JavaScript (no dependencies, no build step)

## Project Structure

```
stage-0/
└── stage-0/
    └── index.html
```

Everything (markup, styles, and script) lives in a single [index.html](stage-0/index.html) file.

## Running Locally

Just open the file in a browser:

```bash
# from the project root
open stage-0/index.html
```

Or serve it with any static server:

```bash
npx serve stage-0
```

## Test IDs

The component exposes `data-testid` attributes for automated testing:

| Element | Test ID |
| --- | --- |
| Card container | `test-todo-card` |
| Complete toggle | `test-todo-complete-toggle` |
| Title | `test-todo-title` |
| Description | `test-todo-description` |
| Priority badge | `test-todo-priority` |
| Status badge | `test-todo-status` |
| Due date | `test-todo-due-date` |
| Time remaining | `test-todo-time-remaining` |
| Tags list | `test-todo-tags` |
| Edit button | `test-todo-edit-button` |
| Delete button | `test-todo-delete-button` |

## Author

Winfred Nkatha — HNG Internship, Stage 0
