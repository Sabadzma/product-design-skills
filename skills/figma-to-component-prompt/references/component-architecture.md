# Preserve the Figma component contract

Start from the controls a designer uses. Draft a direct mapping before adapting to project conventions. Compare a default instance with a customized one. Can a consumer make the same edits independently, at the same level, in the same order, with the same result?

## Map properties and structure

Use one compact mapping in the prompt. For a simple component, one sentence can cover it. For larger ones, group rows by owner and reuse common rows across variants.

| Figma owner and property | Kind, options and default | Code equivalent and default | Dependency or reason for difference |
| --- | --- | --- | --- |

- Keep recognizable component and property names, option values, polarity and defaults. Apply necessary syntax and casing changes consistently. Prefer `showIcon` for “Show icon” over an inverted flag. Preserve even a false default when a configured icon exists.
- Keep variant axes independently selectable and preserve valid combinations. Distinguish boolean properties from string variants. Map editable text to replaceable content at the same scope. Separate actual defaults from sample copy that belongs in documentation.
- Preserve parent, item and nested component boundaries. Match named slots with named slots, child composition or the closest framework equivalent. Preserve order, permitted content, replacement, repetition and empty behavior. Avoid flattening a slot into a fixed list of props or a data array when consumers can compose children.
- Keep instance swaps independent of show/hide controls. A hidden override should return when shown again. Preserve whether the hidden region occupies space. Do not infer visibility from content presence when Figma lets the designer set both.
- Preserve nested property exposure. A parent control that changes several children should remain a single parent control. Keep per-item overrides local. Internal layout frames need no public wrapper.
- Separate transient input states from persistent choices. Map hover and press to real interaction and provide previews in documentation. If selection belongs to the group, derive item selection from it and explain why an independent writable flag would conflict. Identify code-only requirements such as accessible names, stable identities, events and panel links.

## Resolve differences

Prefer direct parity wherever feasible. An existing primitive with a different API can sit behind a thin composition layer if that preserves meaningful controls. A matching screenshot alone does not justify dropping a property. Avoid duplicate sources of truth, gratuitous aliases and breaking existing callers. If compatibility, platform limits, accessibility or confirmed behavior prevent a direct mapping, show the closest alternative, the exact lost capability and its consequence. Ask before a material compromise when the evidence does not settle it.

When an existing API derives visibility from content, test omitted, explicitly false and explicitly true separately. For example, an older component may show any supplied icon while Figma defaults Show icon to false. Keep the explicit flag authoritative. If omitted flags must preserve legacy behavior, document that exception and set the Figma default explicitly in the playground. Check both legacy and new calls.

Choose accessible semantics for the confirmed task. Different consumer contexts can use the same component. Check what the component owns and what the consumer does in response. A consumer updating other content does not by itself establish a new control or API.

Use existing primitives, private helpers or scoped child components when they preserve composition. A separate source file or export required by the framework need not create another independently usable component. See the [nested list example](examples/nested-list.md) for one public component with repeatable children.

## Verify the contract

Give a realistic call site. State who owns content, placement, selection and state changes. Specify callback payload, timing, cancellation and external updates where relevant. Check existing exports and consumers before changing shared behavior.

Prefer native behavior or established primitives. Cover relevant names, roles, keyboard and touch actions, focus restoration, announcements, disabled and pending states, non-color cues, scaling and long labels. Mark missing design treatments as recommendations.

Ask about observable behavior when a choice matters. For example, “Should dismissing the picker preserve edits? I recommend retaining them because the existing editor preserves drafts. Discarding them loses work.” See the [dropdown example](examples/dropdown.md) for limited design access.
