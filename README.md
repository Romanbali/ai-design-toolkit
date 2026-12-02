# AI Design Toolkit

A reusable design and frontend playbook for AI-assisted web development.

The goal: let the product owner describe the problem and user workflows while the coding agent takes responsibility for sound UI/UX decisions, consistent visual design, responsive implementation, and quality checks.

## How to use

1. Add or copy `AGENTS.md` into the root of a web app repository (or adapt it to the agent's instruction format).
2. Before building a feature, ask the agent to read the relevant files in `design-rules/` and `workflows/`.
3. Use `references/` as a curated directory of component libraries and visual references, not as permission to copy assets or code without checking their licenses.
4. For every significant UI change, run the app and complete the UI audit in `workflows/ui-audit.md`.

## Toolkit contents

- `AGENTS.md` — primary instructions for coding agents.
- `design-rules/` — practical rules for UX, visual systems, responsive behavior, and accessibility.
- `references/` — where to find and how to use Square UI, shadcn/ui, and motion/component libraries.
- `workflows/` — repeatable processes for starting a product, redesigning a screen, and auditing UI quality.

## Recommended baseline

For React applications, a practical default is:

- Next.js or Vite + React, according to the project.
- TypeScript.
- Tailwind CSS.
- shadcn/ui for accessible, composable primitives.
- Lucide for consistent icons.
- A restrained motion library only when motion improves comprehension.

Do not introduce a new framework or dependency just because it appears in this toolkit. Respect the existing project's stack and conventions.

## Important: Square UI

Square UI is a template/reference source, not a universal drop-in component package. Inspect its current repository structure, framework version, dependencies, license, and individual template requirements before adopting code. Prefer adapting a small relevant pattern over copying an entire starter into an existing application.

- Repository: https://github.com/zerostaticthemes/square-ui
- Preview: https://square.lndevui.com/

## Guiding principle

A polished interface is not a pile of gradients and cards. It is a clear product structure, predictable interactions, readable content, consistent visual hierarchy, and careful handling of real user states.
