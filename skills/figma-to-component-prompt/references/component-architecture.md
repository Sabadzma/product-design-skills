# Define the component contract

Trace at least one realistic use from consumer input to rendered output. Check related primitives, public exports and affected callers before suggesting a shared abstraction. Justify new shared infrastructure with concrete reuse and regression checks. Keep feature-specific data and business actions with their owners.

Map each significant design property to a public variant, content slot, native attribute, interaction state, internal detail or design-only control. For example, an optional icon can determine its own visibility. Hover and press usually follow input events. A preview control for a pressed state belongs in documentation.

Specify names, types, defaults, valid combinations, composition and a realistic call site where supported. State who owns content, outer dimensions, internal spacing, navigation, data and state. For mutable state, specify initialization, external updates, callback payload and timing, cancellation and disabled behavior. Support multiple control modes only where justified.

Derive semantics from the task. A dropdown that chooses a value and a dropdown that runs commands may need different primitives. Prefer native behavior or proven project components. Describe relevant accessible names, roles, state exposure, keyboard and touch actions, focus movement and restoration, visible focus, announcements, read-only and pending behavior. Check contrast, non-color cues, long or translated text, scaling and narrow containers. Mark missing design treatments as recommendations.

Ask about observable behavior when it changes the contract. For example, “When someone dismisses the picker, should their edits survive? I recommend retaining them because the existing editor preserves drafts. Discarding them simplifies cancellation but loses work.”

See the [dropdown example](examples/dropdown.md) for a decision that changes the implementation.
