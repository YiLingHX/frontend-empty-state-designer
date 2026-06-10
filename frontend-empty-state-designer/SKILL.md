---
name: frontend-empty-state-designer
description: Design and implement complete empty-state experiences for frontend data views. Use when Codex works on list, table, search, dashboard, file, order, task, or CRUD pages that need loading, error, initial-empty, filtered-empty, no-permission, or populated states; when a page currently renders blank areas for empty data; or when UX copy, actions, responsive layout, and verification standards are needed for empty states.
---

# Frontend Empty State Designer

Use this skill to turn data-driven frontend pages into complete stateful experiences instead of rendering blank panels, ambiguous "No data" labels, or dead-end errors.

## Core Workflow

1. Identify the data surface: table, list, card grid, search results, dashboard metric, file browser, task board, order list, or CRUD index page.
2. Inventory states before editing:
   - `loading`: request in progress.
   - `error`: request failed or server returned an unusable response.
   - `empty`: first-use or truly no records.
   - `filtered-empty`: records may exist, but search or filters hide all results.
   - `no-permission`: user cannot view or create records.
   - `data`: normal populated state.
3. Map each state to visible UI, not only branching logic. Each non-data state needs a title, concise explanation, and a recovery path when one exists.
4. Preserve the existing design system. Reuse local buttons, icons, spacing, typography, alerts, skeletons, and layout primitives before adding new styles.
5. Implement state separation explicitly. Avoid treating `[]`, request errors, missing permissions, and filtered results as the same condition.
6. Verify with the checklist below and report results in the required output format.

## State Design Rules

- For `loading`, reserve stable space and avoid layout jump. Prefer skeletons for tables/lists and compact spinners only for small panels.
- For `error`, explain what failed and provide a retry action. Include a secondary action only if it helps the user recover.
- For first-use `empty`, explain what the page is for and offer the primary creation/import/setup action when the user has permission.
- For `filtered-empty`, mention the active search/filter cause and provide "clear search", "reset filters", or equivalent recovery.
- For `no-permission`, avoid creation calls to action. Tell the user what permission is missing and where to request access if the product has that flow.
- For `data`, keep empty-state components out of the DOM unless the framework convention requires hidden mounted components.

## Copy Pattern

Use specific, short copy:

```text
Title: No tasks yet
Body: Create your first task to start tracking ownership and due dates.
Primary action: New task
```

Avoid generic copy:

```text
Title: No data
Body: Nothing here.
```

## Implementation Notes

- Prefer a reusable `EmptyState` component when at least two pages or two states need the same structure.
- Keep icon-only decoration modest. The icon should support recognition, not dominate the work surface.
- Keep cards at 8px radius or less unless the existing system says otherwise.
- Ensure mobile layouts keep text and actions inside their containers.
- Disable impossible actions. For example, do not show `New task` to users without create permission.
- Keep filtering state recoverable. A filtered-empty view must include a one-click way to clear search or filters.

## Required Output Format

When using this skill, respond with:

```markdown
## State Analysis
- Page type:
- States covered:

## Design
- Loading:
- Empty:
- Filtered empty:
- Error:
- No permission:

## Implementation
- Files changed:
- Components added or reused:

## Verification
- Specific empty copy:
- Primary recovery action:
- Filtered-empty differs from first-empty:
- Error has retry:
- Mobile layout checked:
- Existing design system preserved:
```

Omit `No permission` only when the page has no permission concept.

## Verification Checklist

Before finishing, check:

- No state renders a visually unexplained blank region.
- Empty and filtered-empty states use different copy and different recovery actions.
- Error state includes a retry or a clear explanation why retry is unavailable.
- Loading state does not collapse the layout.
- Primary action matches user permission and page purpose.
- Text remains readable and contained at narrow widths.
- Data state still renders normally.
- Styling matches the surrounding product instead of introducing a separate visual language.

## Bundled Example

Open these files in a browser to compare the skill's effect:

- `assets/simple-task-list-before.html`: a basic task list where empty, filtered-empty, and error states collapse into blank content.
- `assets/task-list-after-skill.html`: the same page optimized with this skill, covering data, first-empty, filtered-empty, loading, error, and no-permission states.
- `assets/task-list-empty-state.html`: a fuller standalone demo with the same state coverage.
