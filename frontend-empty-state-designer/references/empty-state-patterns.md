# Empty State Patterns

Use this reference when choosing state-specific UI and copy.

| State | User question | Required UI | Recovery action |
| --- | --- | --- | --- |
| Loading | Is the page working? | Skeleton or stable loading indicator | Usually none |
| Error | What broke? | Error title, short cause, retry affordance | Retry |
| Empty | Why is there nothing yet? | First-use title, value-oriented body | Create, import, connect, or setup |
| Filtered empty | Did my search fail? | Search/filter-specific title and body | Clear search or reset filters |
| No permission | Why can't I see this? | Permission-specific title and body | Request access or contact admin |
| Data | Can I do my work? | Normal page content | Normal actions |

## Copy Heuristics

- Name the object: "tasks", "invoices", "files", "customers".
- Name the cause when known: "No tasks match 'invoice'".
- Make the next step concrete: "Create task", "Clear search", "Retry".
- Keep body text to one sentence unless compliance or permission context requires more.

## Component Shape

```tsx
type EmptyStateProps = {
  icon?: ReactNode;
  title: string;
  description: string;
  primaryAction?: ReactNode;
  secondaryAction?: ReactNode;
};
```

Use this shape as guidance, not a forced API. Match the host project's framework and component conventions.
