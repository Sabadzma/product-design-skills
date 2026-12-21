# Write the standalone prompt

Address the coding agent directly. Combine or omit sections according to complexity. Use the [badge example](examples/badge.md) for a compact handoff. For a small change, group related facts by source, combine the checks into a short list and compress the working agreement into a paragraph. Avoid listing every absent feature.

## Objective and sources

Name the component, purpose, consumers, scope and exclusions. Include direct component and motion references where appropriate, node identifiers, relevant project paths and revision if known and useful. Preserve findings that would otherwise require access to the original session. State inspection limitations and any evidence still needed.

## Contract and implementation

Carry over confirmed decisions and reasons. Describe the implementation strategy, existing infrastructure, API, example use, anatomy, variant mappings, layout, tokens, assets, semantics, interactions and motion as applicable. Use concise tables for comparisons. Distinguish verified details from recommendations and unresolved issues. Explain compatibility risks, dependencies and boundaries.

## Documentation and acceptance

Follow existing documentation conventions. Show basic usage and variants for a primitive. For configurable or stateful components, demonstrate defaults, events, composition and accessibility. For complex components, use the existing Storybook Docs or equivalent playground conventions for live previews, meaningful controls, reset, copyable usage, themes, responsive layouts and interaction or motion demos. Demonstrate callbacks and slots with fixtures or event logs. Keep demo controls outside the public API. Obtain agreement before adding a documentation dependency.

Define done with observable outcomes. Pair each important scenario with its expected result and a verification method. Cover applicable API and rendering tests, keyboard and focus, edge cases, themes, integration, affected callers and playback. Identify which rendered states and dimensions to compare visually. Include actual project commands for relevant type checks, tests and builds when verified. Otherwise require discovery.

## Working agreement to include in the prompt

Adapt to explicit user instructions. By default tell the coding agent to do the following.

1. Check current project instructions, applicable design references and implementation assumptions. Follow project branching conventions and use the assigned workspace. Create a branch only when appropriate and authorized.
2. Preserve confirmed decisions. Raise only unresolved blockers or new material conflicts. Explain the evidence and trade-off, recommend a resolution first and ask at most two questions at once, up to five if needed. Continue on answers without repeating settled questions.
3. Summarize the implementation plan, API, design mappings and any departures. Obtain approval once before editing files unless the user has waived it or already approved that plan. Proceed through implementation, documentation, tests and rendered verification without routine reapproval.
4. Summarize changes and report passed, failed and unperformed checks separately. Identify pre-existing failures when established, remaining discrepancies and limitations.
