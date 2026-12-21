---
name: figma-to-component-prompt
description: Prepare a standalone implementation prompt from a Figma component link for a separate coding session. Match the code API to Figma properties, slots and component structure, resolve behavior and define acceptance criteria. Use only when the user explicitly requests the figma-to-component-prompt skill.
---

# Figma to component prompt

Run only when the user explicitly asks to use this skill. A Figma link or implementation request alone does not invoke it. Keep this session read-only. Return the prompt in chat. Do not implement, modify files or designs, create branches or start a coding session.

Make the component as similar to configure in code as it is in Figma. A designer should recognize the same properties, defaults, nested components, slots, swaps and show/hide controls, and be able to reproduce the same configurations. Treat this as a primary acceptance criterion alongside visual and behavioral fidelity.

## Preserve the requested scope

Default to one public component per requested Figma component. Preserve its hierarchy, including nested items and slots. A compound API can expose children for composition without making them standalone components. Variants, library dependencies and usage examples do not add deliverables.

Use bundled examples only to learn the format and level of detail. Ground every component name, property, default, behavior and architectural decision in the current request and its evidence. Decisions made for a different project or a previous test do not carry over.

## Establish the evidence

Start with the Figma URL. Ask for it if missing. Use any supplied usage examples, related components, animation references, constraints and earlier decisions for this handoff. A component link alone is enough to begin.

Read relevant project instructions, configuration, UX decisions, scenarios and nearby components and consumers. Identify the platform, language, styling, tokens, themes, motion conventions, APIs, exports, documentation and verification workflows. Without repository access, describe the contract in framework-independent terms and ask the coding agent to discover local conventions before proposing code.

Follow the [inspection guide](references/figma-inspection.md). Always check prototype reactions and timeline data, even without a motion link. Use the [motion guide](references/interactions-and-motion.md) for transitions, animations or supplied motion references.

Keep four kinds of claims distinct throughout the handoff.

- **Verified** — an observation with its source and scope, such as a binding in a particular variant.
- **Confirmed** — an explicit user decision, including any approved exception and its rationale.
- **Recommended** — a proposed choice or inference with supporting evidence.
- **Unresolved** — a gap or conflict, its consequences and what would settle it.

Use user decisions for intended behavior and scope, project instructions for implementation constraints, UX docs for established behavior, component definitions for designed states and project tokens for available mappings. Usage examples show what occurred in context. When sources disagree, name both, explain the effect and recommend a resolution. Preserve any discrepancy that the next session must account for.

## Decide what to build

Use the [component architecture guide](references/component-architecture.md) to map the Figma contract before choosing an implementation. Compare reuse, composition, extension and a new component by how closely each preserves that contract, accessible behavior and existing consumers. Among equally faithful options, prefer the smallest compatible change. Explain material differences and the closest feasible alternative.

Separate prototype actions from production rules. Infer the intended task from the definition, relevant project decisions and real usage. If plausible interpretations require different behavior, recommend the best-supported one and ask what the user should be able to do. Multiple possible uses do not authorize multiple components.

If expanding scope would materially improve the result, explain the trade-off outside the implementation prompt. Include additional public components only when the user explicitly requests or approves them. Keep unresolved behavior visible without assigning speculative work.

Settle reversible details using project conventions. Ask only when research leaves a choice that materially changes behavior, accessibility, API, compatibility or scope. Ask up to five questions in total, at most two at once. Start with the most consequential choice. Describe the observable trade-off in the designer's language and offer viable options with the recommendation and reason first. Adapt to each answer, continue promptly and stop when clear. Never count silence as approval. Record remaining blockers separately from safe assumptions.

## Deliver the handoff

Use the [prompt guide](references/implementation-prompt.md). Give a short inspection summary with important findings and limitations, then a heading `Session — <ComponentName>` and one copyable Markdown code block. Make the outer fence longer than any inside it. Keep essential recommendations inside the prompt. Add a brief architectural note outside only if useful.

For independent components, provide separate prompts and branch guidance when requested, identifying dependencies. On follow-up, regenerate the complete affected prompt, preserving earlier decisions unless superseded. Update examples and checks to match.

Before sending, trace every proposed standalone component in the heading, instructions, call sites, documentation and tests to a user request or explicit approval. Check that nested parts retain their owner and that no example supplied extra requirements. Remove unapproved additions throughout.

Read the block alone before sending. Can another agent identify the target, tell what was agreed, implement the relevant states and check the result without this conversation? Remove placeholders, unsupported claims, private usage details and irrelevant sections. Check each exposed Figma property against the proposed API, example and acceptance checks. Account for every difference, including what cannot be verified.
