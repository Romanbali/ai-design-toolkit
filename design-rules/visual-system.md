# Visual system

## Define tokens first

Before building multiple screens, define a small system for:
- Brand and accent colors
- Page and surface backgrounds
- Primary, secondary, muted, and destructive text
- Borders and focus rings
- Spacing scale
- Typography scale and line heights
- Radius and elevation
- Breakpoints and content widths

Prefer CSS variables/design tokens so the whole application can be tuned consistently.

## Color

- Use a restrained palette with semantic roles.
- Check text/background contrast.
- Distinguish interactive, informational, success, warning, and destructive states.
- Avoid using the accent color for every element.
- Do not invent a new color for each component.

## Typography

- Use a readable body size and comfortable line length.
- Establish clear heading levels.
- Use weight, size, and spacing consistently.
- Avoid using too many font families or weights.
- Keep important labels concise and scannable.

## Layout and spacing

- Align content to a consistent grid.
- Use a deliberate spacing scale rather than arbitrary values.
- Give primary content enough room to breathe.
- Keep related items close and separate unrelated groups.
- Use cards only when grouping or hierarchy benefits from them.
- Constrain long text and wide data tables for readability.

## Components

- Define consistent variants for buttons, inputs, badges, cards, menus, and dialogs.
- Use a shared component when the same pattern appears repeatedly.
- Keep component states consistent throughout the product.
- Do not create a design system so elaborate that it slows down shipping.

## Visual direction

Choose a direction that fits the audience and product. A finance dashboard, creator tool, healthcare portal, and editorial website should not all look identical. Use references to identify useful patterns, then adapt them to the product's information and workflows.
