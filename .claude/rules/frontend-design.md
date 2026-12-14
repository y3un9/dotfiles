# Frontend Design

## Scope and responsive layouts

- Apply when designing or changing a web interface. Check the project's design system, components, responsive breakpoints, and browser support targets first. Follow the project's conventions where they exist.
- Automatically select `review-frontend-design` when available for design or review of a user-facing web interface or interaction. For a new feature with an undecided product workflow, first establish the requirements with `draft-prd`.
- Use the fallback breakpoints below only when the project has no breakpoint policy. Measure the CSS viewport width, and use the device names as layout labels.

| Layout | CSS viewport width |
|---|---|
| Mobile | `< 768px` |
| Tablet | `768px ≤ width < 1024px` |
| Desktop | `≥ 1024px` |

- Start with the mobile layout. Design, implement, and check the affected interface in all three layouts. Keep the main task usable in each layout. Check portrait, landscape, and widths just below and at each breakpoint. Add wider layouts with `min-width` when using the fallback breakpoints.
- Give the main task priority on narrow screens. On wider screens, show related context alongside it when that helps the task, such as a list and its detail view or a summary and its trend.

## Reuse components, styles, and page patterns

- Before proposing a UI change, check the project's design rules and the closest existing pages. Identify the shared components, layout and interaction patterns, style classes or utilities, and design tokens those pages already use.
- Reuse an existing component or style directly when it meets the requirement. When a similar page owns its implementation locally, follow its layout or interaction pattern and compose it from existing building blocks. Keep page-specific differences local when sharing them would add unnecessary complexity.
- If there is a gap, compare extending the shared component or style with a local implementation. Expand shared code when the difference fits its responsibility and existing callers can keep their expected behaviour. Check affected existing pages for appearance, interaction states, and accessibility. If a new implementation is needed, reuse the compatible primitives, styles, and tokens, and explain the gap in the plan.

## Browser compatibility and verification

- Cover Safari on iOS, iPadOS, and macOS, Chrome on Android, and any other browsers required by the project. Check CSS and Web API support against the project's supported browser and OS versions. Use feature detection and provide a usable fallback where support varies.
- For the affected flows, check safe areas, browser chrome and viewport sizing, the on-screen keyboard, scrolling, and touch. Make essential actions available without hover.
- Exercise the key flows on representative viewports and target browsers. Use real devices where available for platform-specific behaviour, and state which checks ran on real devices, which used emulation, and which are still unverified.

## Design references and interface clarity

- Start with the simplest interface that lets users complete the most common tasks. Show the information and controls they need by default. Add complexity when an explicit requirement or the task calls for it.
- Make the current task and primary action easy to identify. Put frequently used actions where users naturally look, and use labels that make the outcome clear. Reduce the steps and decisions needed to complete common tasks. Keep necessary confirmation for actions with significant consequences.
- Provide sensible defaults for common tasks. Offer additional controls or customization through advanced options, settings, or a dedicated entry point when users need them.
- Compare best practices from similar applications and use the pattern that best fits the user's task, platform, and project conventions as the basis for the primary recommendation. Consult the [app design cases](../../.agents/skills/review-frontend-design/references/app-design-cases.md) when relevant.
- Consult current official guidance when designing or revising visuals, layouts, interactions, motion, and accessibility. Prefer patterns that fit the task and the project's visual and interaction conventions.
  - Within the project's conventions, prefer Apple's [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/) and [Design Resources](https://developer.apple.com/design/resources/) as references for the full design system.
    - **Visual design and design language.** Study composition, grids, visual hierarchy, [typography](https://developer.apple.com/design/human-interface-guidelines/typography), [color](https://developer.apple.com/design/human-interface-guidelines/color), icons, imagery, and [materials](https://developer.apple.com/design/human-interface-guidelines/materials). Choose a coherent treatment across screens.
    - **Components and patterns.** Study how components, their states, and recurring patterns work together, including navigation, lists and detail views, forms, overlays, and feedback. Choose patterns that fit the task, platform, and accessibility needs.
    - **iOS, iPadOS, and macOS** for everyday layouts, navigation, interactions, and accessibility.
    - [**Apple Watch (watchOS)**](https://developer.apple.com/design/human-interface-guidelines/designing-for-watchos) for glanceable status and quick actions that take one or two steps.
    - [**CarPlay**](https://developer.apple.com/design/human-interface-guidelines/carplay) for easy-to-scan information and short interactions in control interfaces.
    - [**Apple TV (tvOS)**](https://developer.apple.com/design/human-interface-guidelines/designing-for-tvos) for readability at a distance, clearly visible focus, and predictable directional navigation.
    - [**Apple Vision Pro (visionOS)**](https://developer.apple.com/design/human-interface-guidelines/designing-for-visionos) for spatial hierarchy, comfortable motion, and choosing the level of immersion that suits the task.
  - Google [Android Design](https://developer.android.com/design/ui/mobile) and [Material Design](https://m3.material.io/).
  - Microsoft [Fluent Design](https://fluent2.microsoft.design/) and [Fluent UI](https://fluent2.microsoft.design/components/web/react).
- For dashboards, monitoring views, and control interfaces, keep key status in a consistent, easy-to-scan location. Group related information with spacing, and keep readings legible over changing backgrounds such as maps and video.
- Separate high-impact commands from areas used for frequent clicks or taps. Show when a command has been sent, is running, succeeds, or fails. Flag stale data and lost connections when they affect the operator's view.
- Show what the user can do next in loading, empty, error, and success states where relevant.
- Preserve the user's selection, browsing position, or task progress when opening details or secondary actions and when returning to the main view.
- Where users both look for known items and explore unfamiliar ones, offer direct search and a browsable structure such as categories, collections, or recommendations.
- Translate visual roles such as primary and secondary text, surfaces, primary actions, selection, dividers, overlays, and status into the project's semantic design tokens. Reuse shared scales for typography, spacing, corner radii, elevation, and motion. Define missing tokens in the project's shared theme or token source when needed.
- Check touch targets, keyboard navigation and visible focus, screen reader labels and status announcements, contrast, and reduced motion. Use motion when it helps explain a change or guides attention.
