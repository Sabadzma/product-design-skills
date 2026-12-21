# Segmented controls contract excerpt

This fictional example shows how to keep one visual API when a designer confirms two different uses. The example names, defaults and constraints apply only to this illustration.

## Shared design contract

| Figma owner and property | Definition | Recommended code mapping | Behavior |
| --- | --- | --- | --- |
| Group / Type | Text (default), Icon | type = "text" or "icon" | Applies to all items |
| Group / Floating | Boolean, false | floating = false | Changes appearance only |
| Group / Item slot | Ordered items, three by default | Item children in order | Consumer supplies real choices. Three sample items belong in the story |
| Item / Item title | Text, “Option” | itemTitle = "Option" | Use the localized title as the icon-only accessible name |
| Item / Swap icon | Instance swap, Monitor | swapIcon = Monitor | Preserve the chosen icon in text mode |
| Item / Show badge | Boolean, false | showBadge = false | Hide the badge and its gap without resetting the badge slot |
| Item / Badge | Slot, empty | badge slot, empty | Render only when populated and enabled |
| Item / Active | Boolean, first item active in example | Derived from group value | One selected item is required |
| Item / State | Initial, Hovered, Pressed | Input and preview states | Initial at rest |

Recommended composition in pseudocode

```text
SegmentedControl(value="all", onValueChange=setFilter, accessibleName="Filter")
  Item(value="all", itemTitle="All")
  Item(value="new", itemTitle="New", showBadge=false, badge=Badge("3"))

SegmentedTabs(value="info", onValueChange=setPanel, accessibleName="Details", floating=true)
  Item(value="info", itemTitle="Info", panel=InfoPanel)
  Item(value="history", itemTitle="History", panel=HistoryPanel)
```

Keep the two roots distinct. The first uses radio semantics. The second links tabs to panels. Both need stable item values, accessible names and change events in code.

The prototype toggles the pressed item on release. The confirmed rule keeps exactly one selected. Preserve the release animation, ignore reselection and emit once for a different value.

Verify that turning Show badge on displays “3”, hiding it collapses the gap, and showing it again restores “3”. Reorder the items and verify selection follows the value. Verify only the tabs expose panels.
