# Eisenhower Matrix — Smart Task Manager with Subtasks & WIP Limit

A visual task planner based on the **Eisenhower Matrix** with drag-and-drop, nested subtasks (up to 5 levels), batch operations, WIP, and data export/import.

## Key Features

- **4 quadrants**: Urgent & Important / Important & Not Urgent / Delegate / Eliminate
- **Nested subtasks** – up to 5 levels, progress indicators
- **Drag & drop** – move between quadrants, change parent tasks
- **WIP limit** – max 3 active tasks at once
- **Batch operations** – multi-select (Ctrl+Click), complete, delete, copy, paste, make subtask, promote
- **Inline editing** – click title to rename, add subtasks
- **Customizable quadrants** – names, descriptions, colors
- **Text import** – supports indentation (3 spaces or Tab) for hierarchy
- **Backup/Restore** – JSON export/import
- **Meeting JSON import** – a meeting's agreements become tasks: one meeting = one root task with subtasks, added without touching existing tasks
- **i18n** – Russian / English (auto-detects browser language)

## Tech Stack

- Pure HTML5 / CSS3 / JavaScript (ES6)
- LocalStorage
- No external dependencies

## Documentation

Full specification — data model, algorithms, UI behavior, code map and implementation notes — is in [PROJECT_DESCRIPTION.md](PROJECT_DESCRIPTION.md) (Russian).

## Testing

End-to-end tests run on Playwright (WebKit, headless). They open `EisenhowerMatrix.html` directly via `file://`, each test in an isolated browser context.

```bash
npm install
npx playwright install webkit

npm test            # run all tests
npm run test:ui     # Playwright UI mode
npm run test:debug  # step-by-step debugging
```

Test files live in `tests/e2e/`: smoke, tasks, WIP limit, drag & drop, text import, meeting import, clear-completed, localStorage migration. On failure, Playwright saves a screenshot and trace to `test-results/`.

## Quick Start

1. Download `EisenhowerMatrix.html`
2. Open in any modern browser
3. All data saves locally

## Import Format Example
Main task
   Subtask 1 (level 2)
      Sub-subtask (level 3)
   Subtask 2
Another main task

## Meeting Import (JSON)

"Load JSON" accepts two kinds of files and tells them apart automatically:

- **Backup** (`{tasks, quadrantConfig, language}`) – replaces all tasks, as before.
- **Meeting** (`"format": "eisenhower-meeting-import"`) – adds tasks without touching existing ones. The meeting becomes one root task (quadrant 2); its agreements become nested subtasks. `urgent` puts a task in quadrant 1, `due` and `context` map to the due date and topic, `done` marks it completed, `children` adds deeper nesting (up to 5 levels in total).

Format specification and rules for generating the JSON: [MEETING_IMPORT_FORMAT.md](MEETING_IMPORT_FORMAT.md).

A ready-to-import example: [meeting-import-example.json](meeting-import-example.json) — download it and load it via "Load JSON" to see the result (it adds tasks without touching yours).

## License
MIT

**Live demo** – just open the HTML file in your browser.