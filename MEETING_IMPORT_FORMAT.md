# JSON Rules for Importing a Meeting into the Eisenhower Matrix

Format: `eisenhower-meeting-import`, version 1. Agreed on 2026-11-27.

## Purpose

- One meeting → one JSON file → one top-level task in the matrix.
- The meeting becomes the level-1 task, its agreements become nested subtasks, and details of an agreement become tasks of the next level.
- A matrix backup file (`{tasks, quadrantConfig, language}`) is recognized by its `tasks` array and handled by the regular backup import; this format is distinguished by the `format` field.
- Only what becomes tasks goes into the JSON. Meeting metadata (participants, tags, timecodes, audio, link to the note) stays in the note.

## Top level

```json
{
  "format": "eisenhower-meeting-import",
  "version": 1,
  "title": "Meeting 27.11.2026 — Release planning",
  "agreements": [ ... ]
}
```

| Field | Type | Required | Rule |
|---|---|---|---|
| `format` | string | yes | Always `"eisenhower-meeting-import"` |
| `version` | number | yes | `1` |
| `title` | string | yes | Title of the meeting task. Template: `Meeting DD.MM.YYYY — Topic`. The meeting date goes inside the title; there is no separate field for it |
| `agreements` | array | yes | The agreements — subtasks at level 2. An empty array is allowed (a meeting with no agreements) |

## Agreement element

The field set is the same at every nesting level — for an agreement and for tasks nested under it.

```json
{
  "title": "Alex — prepare and show the release checklist",
  "due": "2026-12-04",
  "urgent": true,
  "context": "Re: Release checklist",
  "done": false,
  "children": [ ... ]
}
```

| Field | Type | Required | Rule |
|---|---|---|---|
| `title` | string | yes | A self-contained action wording with the owner in the text ("Alex — prepare…"). There is no separate "owner" field |
| `due` | string | no* | Task deadline. Formats: `"YYYY-MM-DD"` or `"YYYY-MM-DDTHH:mm"`. The import converts it to the matrix date format |
| `urgent` | boolean | no | `true` — quadrant 1 (urgent & important). Field absent or `false` — quadrant 2 (important & not urgent) |
| `context` | string | no | Task context (the "topic/context" field in the matrix) |
| `done` | boolean | no | `true` — task completed. Defaults to `false` |
| `children` | array | no | Tasks nested under this one — level 3 and deeper. Same field set for each of them |

\* `due` is optional in the schema, but must be filled whenever the note states a deadline (see "Deadline rules").

## Content rules

1. `agreements` mirrors the "Agreements (final)" section of the note (Договорённости), 1:1, in the original order. No numbering is stored — the array order is the order.
2. Details from the "Tasks for the stream" table of the note (who requested, timecodes) are not carried into the JSON: whatever is useful goes into the `title` wording, and the note remains the source of record.
3. A row from "Tasks for the stream" that elaborates an agreement may become a task nested under that agreement.
4. `done: true` — only for items completed during the meeting itself ("done during the meeting"). Principle items (for example, "the new process applies until the policy is approved") are included as regular subtasks — nothing is skipped.
5. Empty fields are not written: no deadline → no `due`; no urgency → no `urgent`; no context → no `context`.

## Deadline rules (`due`)

| Deadline in the note | `due` | `urgent` |
|---|---|---|
| A specific date ("by December 4", "by 12/01") | That date | `true` |
| A weekday ("by Friday") | The nearest such date after the meeting day (compute the concrete date) | `true` |
| A monthly or quarterly deadline ("by the end of December", "within the quarter") | Normalized date (end of December → `2026-12-31`; end of quarter → last day of the quarter) | — |
| No deadline | Field is omitted | — |

## Urgency rules (`urgent`)

- Every agreement from a meeting is important by definition, so everything lands in quadrant 1 or 2.
- Urgent (Q1) — only when the deadline is on a day scale: a specific date, or a weekday converted to a concrete date.
- Monthly and quarterly deadlines, and the absence of a deadline — quadrant 2.
- Quadrants 3 and 4 are never used — tasks there quickly sink out of sight.
- A nested task may be more urgent than the task above it — the import carries this over as is; anything can be moved by drag & drop at any time.

## Context rules (`context`)

- The field is optional; the filling rules will be refined through actual use.
- Base rule: fill it only when the agreement names something concrete — for example, an email subject. Nothing concrete — omit the field.

## Matrix constraints the format respects

- Nesting depth is limited to five levels (`MAX_LEVEL`): the meeting is level 1, agreements are level 2, nested steps are levels 3–5 — no more than three levels of nesting inside one agreement.
- The matrix stores a due date together with time (`"YYYY-MM-DDTHH:mm"`); the JSON may provide a date without time — the import adds a zero time.
- If an element that has nested tasks is completed, all nested tasks are marked completed too — the matrix does not allow completing a task while its subtasks are open.
- A nested task may be more urgent than the task above it — such an import is allowed.

## Field mapping to matrix tasks

| JSON field | Matrix field |
|---|---|
| top-level `title` / `title` | `title` |
| `due` | `date` |
| `urgent` → Q1, otherwise Q2 | `quadrant` (1 or 2) |
| `context` | `topic` |
| `done` | `completed` |
| `children` | `parentId` — on import the tree is flattened into a task list, each task referencing the task above it |

## Import validation (what the matrix checks)

- `format == "eisenhower-meeting-import"`, `version == 1`.
- `title` — a non-empty string; `agreements` — an array.
- Every element: `title` — a non-empty string; if `due` is present — a string in `YYYY-MM-DD` or `YYYY-MM-DDTHH:mm` form; `urgent` and `done` — booleans; `children` — an array.
- Elements deeper than level 5 are skipped; the final import message reports how many were skipped.
- A file with a `tasks` array at the top level is a matrix backup and is handled by the regular backup import, not this one.

## Full example

A ready-to-import copy of this example lives in [meeting-import-example.json](meeting-import-example.json).

```json
{
  "format": "eisenhower-meeting-import",
  "version": 1,
  "title": "Meeting 27.11.2026 — Release planning",
  "agreements": [
    {
      "title": "Alex — prepare the release checklist and show it to the team",
      "due": "2026-12-04",
      "urgent": true,
      "context": "Re: Release checklist",
      "children": [
        {
          "title": "Draft the checklist: scope, owners, dates",
          "due": "2026-12-01"
        },
        {
          "title": "Review the checklist with the team lead",
          "due": "2026-12-04"
        }
      ]
    },
    { "title": "Maria — prepare the architect's opinion on the new integration" },
    { "title": "Keep the current process until the new one is approved" },
    { "title": "Split the next discussion: backend and frontend — separately" },
    { "title": "Inform stakeholders about the outcome of the review" }
  ]
}
```
