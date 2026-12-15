# Progress Tracker

Update this file whenever the current phase, active feature, or implementation state changes.

## Current Phase

- Foundation — design system and UI primitives

## Current Goal

- Implement `context/feature-specs/01-design-system.md`: shadcn/ui, Lucide, `cn()` helper, dark-theme-aligned primitives.

## Completed

- Design system (`context/feature-specs/01-design-system.md`): shadcn/ui (base-nova), Lucide, `lib/utils.ts` `cn()`, primitives (Button, Card, Dialog, Input, Tabs, Textarea, ScrollArea), Ghost dark tokens in `globals.css`.

## In Progress

- None.

## Next Up

- Features that depend on shared UI primitives (per `context/project-overview.md`).

## Open Questions

- Add unresolved product or implementation questions here.

## Architecture Decisions

- Add decisions that affect the system design or data model.

## Session Notes

- shadcn v4 `init -d` installs `cn` package; `lib/utils.ts` re-exports `cn`. UI files import from `"cn"` directly — do not edit `components/ui/*` per spec.
- `<html>` has `dark` class; `:root` uses Ghost token values (no light theme).
