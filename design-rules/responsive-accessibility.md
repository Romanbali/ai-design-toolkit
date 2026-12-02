# Responsive design and accessibility

## Responsive behavior

Design mobile and desktop intentionally.

- Start with the narrow layout for content-heavy or task-focused products, then expand for desktop.
- Use flexible layouts and sensible max-widths.
- Avoid fixed widths that cause horizontal scrolling.
- Collapse navigation deliberately; keep the current page and primary actions discoverable.
- Convert dense tables to a usable responsive pattern (horizontal scroll with clear affordance, prioritized columns, or stacked rows).
- Ensure dialogs fit within small viewports and remain scrollable.
- Keep touch targets comfortable and avoid tightly packed controls.
- Check long labels, translated text, empty states, and validation messages for overflow.

## Accessibility baseline

- Semantic HTML before ARIA.
- Correct heading hierarchy and landmarks.
- Every input has a programmatic label.
- Keyboard navigation works in logical order.
- Focus is visible and not obscured.
- Dialogs manage focus and return it when closed.
- Color contrast is sufficient for text and controls.
- Status is conveyed with text/icon as well as color.
- Images have useful alternative text when meaningful; decorative images are ignored by assistive technology.
- Respect `prefers-reduced-motion`.
- Do not disable browser zoom.

## Verification

Test representative widths such as 360px, 768px, 1024px, and 1440px where practical. Check keyboard-only navigation and browser zoom. Use automated accessibility checks as a supplement, not a replacement for manual review.
