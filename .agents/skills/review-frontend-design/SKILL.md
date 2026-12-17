---
name: review-frontend-design
description: Evaluate a web interface or proposed UI change for usability, responsive layout, accessibility, and consistency with existing components. Use when asked to design or review a user-facing interface or flow. Skip incidental frontend changes that leave the interface and interaction unchanged.
---

# Review frontend design

Use [frontend-design](../../../.claude/rules/frontend-design.md) for the shared requirements where available.

1. Identify the main task and its entry point. Open the closest comparable pages and match the affected controls and layout to their existing components, tokens, and patterns. Identify which existing screens to check if a shared component would change.
2. Walk through the task to its result. Check where users first look for the primary action, what its label promises, and which choices are required. Exercise the loading, empty, error, and success states that affect the task. On retry or return from a secondary screen, check which inputs and progress are preserved and what users have to repeat.
3. Exercise the affected path on mobile, tablet, and desktop, including portrait, landscape, and widths just below and at relevant breakpoints. Use the project's browser targets and try the relevant touch and keyboard paths. Check visible focus, accessible names, status announcements, and contrast. For platform-specific findings, record the browser, viewport, input method, and whether the evidence came from a real device, emulation, or source inspection. Mark gaps explicitly.
4. Prioritize findings by their impact on task completion. Identify the screen or component, what happens to the user, the proposed change, and how to verify it. For a simpler flow, compare the current and proposed paths from the same entry point to the same result. Identify which steps and decisions are removed and where users can still find secondary controls.

When a comparable product would help resolve a design choice, read the relevant
section of [app design cases](references/app-design-cases.md). Choose a case
with similar user tasks, screen size, or input method. Explain what carries
over and what needs adapting. For a focused fix with an established project
pattern, the existing page and components are usually enough.

When the user asks for a review, report findings. Follow the normal plan and edit workflow for implementation.
