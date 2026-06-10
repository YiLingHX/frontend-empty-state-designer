# Frontend Empty State Designer

A Codex Skill for designing and implementing complete empty-state experiences in frontend data views.

This skill helps improve list, table, search, dashboard, file, order, task, and CRUD pages by covering the states that often get missed:

- Loading
- Error
- First-use empty
- Filtered or search empty
- No permission
- Populated data

## Repository Contents

- `frontend-empty-state-designer/SKILL.md` - the core Codex Skill file.
- `frontend-empty-state-designer/agents/openai.yaml` - UI metadata for the Skill.
- `frontend-empty-state-designer/references/empty-state-patterns.md` - reusable empty-state patterns and copy guidance.
- `frontend-empty-state-designer/assets/simple-task-list-before.html` - a simple page before applying the Skill.
- `frontend-empty-state-designer/assets/task-list-after-skill.html` - the same page improved with the Skill.
- `frontend-empty-state-designer/assets/task-list-empty-state.html` - a fuller standalone demo.

## Demo

Open these files directly in a browser:

1. `frontend-empty-state-designer/assets/simple-task-list-before.html`
2. `frontend-empty-state-designer/assets/task-list-after-skill.html`

The first page intentionally renders blank content for empty and error states. The second page shows how the Skill improves the same task list with state-specific copy, layout, and recovery actions.

## Suggested GitHub Repository Settings

- Repository name: `frontend-empty-state-designer`
- Description: `Codex Skill for designing robust empty, loading, error, and no-result states in frontend pages.`
- Visibility: Public
- Add README: Off if uploading this folder, because this repository already includes one.
- Add .gitignore: Off if uploading this folder, because this repository already includes one.
- License: MIT

## Validation

The Skill has been checked with the Codex `skill-creator` validation script:

```bash
quick_validate.py frontend-empty-state-designer
```

