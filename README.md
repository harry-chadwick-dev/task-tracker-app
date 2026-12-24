# Task Tracker Web Application

A responsive task-tracking web application built with vanilla **HTML5, CSS3, and JavaScript** featuring client-side validation, priority tagging, state filtering, and `localStorage` persistence.

## Features
- **Add, Complete & Delete Tasks:** Full CRUD workflow with real-time DOM updates.
- **Priority Tagging:** Categorize items as High, Medium, or Low priority.
- **Status Filtering:** Toggle between All, Active, and Completed views.
- **Input Validation & XSS Safety:** Rejects empty submissions and safely renders user text via `textContent`.
- **Persistent State:** Automatically saves and restores tasks using browser `localStorage`.

## Edge Cases Tested
- Submitting whitespace-only inputs triggers an accessible validation alert instead of adding blank items.
- Long task descriptions wrap cleanly on mobile viewports without breaking button alignment.
- Refreshing or closing the browser preserves task order, priority badges, and completion states.

## Running Locally
1. Clone the repository: `git clone https://github.com/<your-username>/task-tracker-app.git`
2. Open `index.html` in any modern web browser.
