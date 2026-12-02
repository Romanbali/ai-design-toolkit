# Workflow: UI/UX quality audit

Review the actual rendered application, not only the source code.

## Product clarity
- [ ] Page purpose is obvious.
- [ ] Main action is easy to identify.
- [ ] Navigation labels are understandable.
- [ ] Content order matches user priorities.

## Visual consistency
- [ ] Typography follows a clear hierarchy.
- [ ] Spacing and alignment are consistent.
- [ ] Colors have semantic roles and adequate contrast.
- [ ] Components use consistent sizes, radii, borders, and states.
- [ ] Layout avoids unnecessary cards, gradients, and decoration.

## Interaction and states
- [ ] Links navigate to the expected destinations.
- [ ] Buttons perform their promised actions.
- [ ] Forms validate and explain errors.
- [ ] Loading, empty, error, success, and disabled states are handled.
- [ ] Destructive actions are clear and appropriately confirmed.
- [ ] Keyboard navigation and focus behavior work.

## Responsive behavior
- [ ] Narrow mobile viewport works without accidental horizontal overflow.
- [ ] Desktop layout uses space effectively.
- [ ] Navigation, tables, dialogs, and forms adapt intentionally.
- [ ] Long content and validation messages do not break layout.

## Technical quality
- [ ] No obvious console/runtime errors.
- [ ] Typecheck/lint/tests/build run where available.
- [ ] No dead controls or fake interactions.
- [ ] No avoidable dependency duplication.
- [ ] Accessibility checks are performed where tooling is available.

## Report

Summarize:
- Critical blockers
- High-impact usability issues
- Visual inconsistencies
- Responsive/accessibility issues
- Checks run and anything not verified

Fix the issues you can before reporting completion.
