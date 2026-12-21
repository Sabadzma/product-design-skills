# Write the standalone prompt

Address the coding agent directly. Combine or omit sections according to complexity. Use the [badge example](examples/badge.md) for a compact handoff. For a small change, group related facts by source, combine the checks into a short list and compress the working agreement into a paragraph. State each decision once. Map shared properties once at their owner. Collapse repeated states into rules and exceptions. Keep exact values, consequential conflicts and observable tests. Omit the inspection transcript and generic checklists.

## Objective and sources

Name the requested public component, purpose, consumers and exclusions. Identify its nested parts and how they compose. Keep independent alternatives out of the title and deliverables unless requested or approved. Include direct component and motion references where appropriate, node identifiers, relevant project paths and revision if known and useful. Preserve findings that would otherwise require access to the original session. State inspection limitations and any evidence still needed.

## Contract and implementation

Include the Figma-to-code property mapping, preserving exact design names, defaults and nested ownership. Show a usage example that exercises the most informative combination of properties, slots or overrides. Highlight any lost capability and distinguish code-only additions. Carry over confirmed decisions and reasons. Describe the implementation strategy, existing infrastructure, API, example use, anatomy, variant mappings, layout, tokens, assets, semantics, interactions and motion as applicable. Use concise tables for comparisons. Distinguish verified details from recommendations and unresolved issues. Explain compatibility risks, dependencies and boundaries.

## Documentation and acceptance

Follow existing documentation conventions. Mirror the Figma property panel in control labels, grouping, options, defaults and dependencies where possible. Use editable examples for swaps, slots and nested components. Reset to the verified design defaults or document differences. Show basic usage and variants for a primitive. For configurable or stateful components, demonstrate defaults, events, composition and accessibility. For complex components, use the existing Storybook Docs or equivalent playground conventions for live previews, meaningful controls, reset, copyable usage, themes, responsive layouts and interaction or motion demos. Demonstrate callbacks and slots with fixtures or event logs. Keep demo controls outside the public API. Obtain agreement before adding a documentation dependency.

Require a parity check against the mapping. Reproduce the default and a customized instance using only the public API. Change controls independently, replace and reorder slot content where supported, hide and restore configured content, and reset. Check structure, spacing, retained overrides and defaults. Report remaining differences and their causes. Include contrast findings and require rendered checks for unresolved pairs.

Define done with observable outcomes. Pair each important scenario with its expected result and a verification method. Cover applicable API and rendering tests, keyboard and focus, edge cases, themes, integration, affected callers and playback. Identify which rendered states and dimensions to compare visually. Include actual project commands for relevant type checks, tests and builds when verified. Otherwise require discovery.

## Working agreement to include in the prompt

Adapt this compact paragraph to the user's instructions.

> Verify current sources and conventions in the assigned workspace. Branch only when appropriate and authorized. Preserve settled decisions and the stated component hierarchy. Obtain agreement before adding any independent public component. Raise only blockers or new material conflicts with a recommendation and rationale, at most two questions at once and five total. Summarize the plan, API mappings and departures for one approval before edits unless already approved or waived. Then implement, document, test and verify the rendered result. Report changes, passed, failed and unperformed checks, known prior failures and remaining differences.
