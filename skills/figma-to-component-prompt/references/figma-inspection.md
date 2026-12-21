# Inspect the component

Resolve the selected node using read-only design capabilities. For a page, frame or section, trace which definitions contain instances of others, including through slots. Use that evidence and the request to distinguish the target from its parts, variants and demonstrations. Separate component sets on the canvas can belong to one hierarchy. Respect an explicitly targeted child. Ask which target to use only if several plausible targets remain. Follow instances to their main component and parent set when accessible. Compare the selected instance with its definition, including overrides, nested swaps and visibility. Preserve the intended starting variant separately from library defaults.

If the definition is inaccessible or detached, describe only the visible instance and mark unknown defaults and coverage. If the whole file is blocked, request an accessible link, screenshots or exported design data while continuing independent project research. Without enough evidence to identify the component and its purpose, report the blocker instead of inventing a specification.

## Record what the designer can configure

Inspect the property definitions on the owning component or set and trace their bindings to actual layers and exposed nested instances. Read the default variant, then compare configured instances. Capture the exact designer-facing names, property kinds, option spelling and order, defaults, descriptions, scope and dependencies. Keep internal IDs for disambiguation only. Group repeated definitions by owner path so identically named child properties stay distinct.

For slots, inspect default children, permitted content, preferred instances, multiplicity, insertion order and empty behavior. Distinguish suggested swaps from enforced constraints. Trace which layer each boolean controls, what remains configured while hidden, and whether hiding it collapses a gap. Check combinations such as a swapped icon with visibility off. Distinguish a hidden property from one that is unavailable in a variant.

If structured definitions are inaccessible, report exactly which parts of the contract are unknown. Screenshots and populated instances alone cannot verify editable controls, slot restrictions or defaults.

## Compare structure with rendered examples

- Inspect screenshots alongside structured data. Trace anatomy, slot boundaries, nested components, properties, defaults and conditional visibility. Separate sample text and design controls from consumer content.
- List variant dimensions, supported combinations and known exclusions. For large sets, sample the default, each distinct layout or behavior, boundaries and combinations that affect each other. Report inspected coverage and omitted states. Missing combinations alone do not establish invalidity.
- Check auto-layout direction, alignment, padding, gaps, constraints, wrapping, clipping, minimum and maximum sizes. Distinguish fixed, content-sized and parent-controlled dimensions. A single frame width cannot establish a breakpoint.
- Compare supplied usages for optional regions, responsive overrides, composition and which layer handles events. Generalize examples with neutral content. Exclude usage links, product names and business data unless explicitly requested, including when the original URL points to a product screen.

## Map the design to the project

For significant typography, colors, spacing, borders, radii, shadows and effects, record the layer and state, binding or measured value, mode, project equivalent and evidence status. Trace variable aliases where available. Verify semantic purpose across themes. Equal values in one mode only establish a candidate match. Flag missing equivalents and avoid introducing global tokens silently.

Calculate contrast for distinct text and essential visual cues against their actual adjacent backgrounds across available states and themes. Resolve opacity and underlying layers first. Use a reliable calculator or relative luminance ratio (lighter + 0.05) / (darker + 0.05). Compare unrounded results against the project's applicable standard. For web WCAG AA, check [normal text at 4.5:1 and large text at 3:1](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) and [required non-text cues at 3:1](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html) where applicable. An unselected option can still be interactive. Report failures with state, color pair, ratio, threshold and proposed semantic alternative. Flag uncertain backgrounds for rendered checks. Preserve the source values and disclose proposed changes.

Match icons and assets to existing resources. Record size, cropping, aspect ratio, theme behavior and whether the asset conveys meaning. Identify missing source assets and how to locate them again. Avoid dependence on expiring URLs.

Check reactions and timeline tracks on the target and relevant descendants. Distinguish inspected nodes with no reactions from unavailable, truncated or uninspected data. Include coverage limits in the prompt.
