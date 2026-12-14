---
name: review-frontend-design
description: Evaluate a web interface or proposed UI change for usability, responsive layout, accessibility, and consistency with existing components. Use when asked to design or review a user-facing interface or flow. Skip incidental frontend changes that leave the interface and interaction unchanged.
---

# Review frontend design

1. Identify the main user task and its entry point. Inspect the existing page or design and the closest comparable pages, shared components, tokens, and layout conventions.
2. Walk through the task to its result. Check that the common action is easy to find, defaults make sense, state changes are visible, and users can recover after an error or interruption. Review loading, empty, error, and success states when they affect the task.
3. Check the affected layouts using the project's breakpoints and browser targets. Consider touch, keyboard navigation, visible focus, accessible names, and contrast. Report which flows were tested in a browser or on a device and which were assessed only from source or design.
4. Prioritize findings by their impact on task completion. Identify the screen or component, explain what happens to the user, recommend a change that fits project conventions, and describe how to verify it. Use relevant design precedents from the project's guidance when they clarify a choice.

When a comparable product would help resolve a design choice, read the relevant
section of [app design cases](references/app-design-cases.md). Choose a case
with similar user tasks, screen size, or input method. Explain what carries
over and what needs adapting. For a focused fix with an established project
pattern, the existing page and components are usually enough.

When the user asks for a review, report findings. Follow the normal plan and edit workflow for implementation.
