# UI/UX product design rules

## Start with the user task

For each screen, identify:
- Who is using it?
- What are they trying to accomplish?
- What information do they need?
- What is the next obvious action?
- What could go wrong, and how will the interface help?

Prefer a short, clear path to the user's goal over feature density.

## Information architecture

- Group related functions under understandable labels.
- Keep navigation consistent across the product.
- Use progressive disclosure for advanced or infrequent controls.
- Make page titles and current location obvious.
- Preserve context when opening dialogs, details, or nested workflows.
- Avoid navigation items that lead nowhere.

## Interaction patterns

- Use buttons for actions and links for navigation.
- Make the primary action visually clear; keep secondary actions quieter.
- Confirm destructive or irreversible actions and explain the consequence.
- Prevent accidental duplicate submissions where appropriate.
- Provide inline validation close to the field that needs attention.
- Preserve user input after recoverable errors.
- Use dialogs only for focused tasks; do not hide entire workflows in modal stacks.

## Required states

For each meaningful component or screen, consider:
- Initial/default
- Hover (where applicable)
- Keyboard focus
- Active/pressed
- Disabled
- Loading
- Empty/no results
- Error
- Success/confirmation
- Permission or unauthenticated state, where relevant

Do not show a spinner forever. Provide retry or recovery guidance when possible.

## Content and forms

- Use plain language and specific action labels.
- Explain why sensitive or optional information is requested.
- Mark required fields clearly.
- Use appropriate input types, autocomplete, and constraints.
- Show field-level errors and a useful form-level summary for complex forms.
- Avoid asking for information already known to the product.

## Accessibility

- Use semantic landmarks and heading order.
- Associate labels and descriptions with form controls.
- Ensure keyboard access and visible focus.
- Do not rely on color alone to communicate status.
- Provide accessible names for icon-only controls.
- Respect reduced motion and zoom.
