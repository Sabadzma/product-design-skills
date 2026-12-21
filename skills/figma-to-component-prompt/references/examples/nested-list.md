# Nested list contract excerpt

In this fictional project, the designer requested a FeatureList. The library contains separate definitions for the list and its row. A usage screen shows the list inside a card. The list owns the rows and the consumer owns the surrounding card.

## Session — FeatureList

```markdown
Implement FeatureList. Expose its row as FeatureList.Item for use inside the list's ordered Items slot.

| Figma owner and control | Default | Recommended mapping |
| --- | --- | --- |
| List / Density | Regular | density accepts regular or compact and applies to every row |
| List / Items | Empty | Ordered, repeatable FeatureList.Item children |
| Item / Label | Feature | label, editable per row |
| Item / Icon | Check | icon, independently swappable per row |
| Item / Show icon | True | showIcon controls the icon and its gap |
| Item / Detail | Empty | Optional detail slot owned by that row |

Illustrative composition

    FeatureList(density="compact")
      FeatureList.Item(label="Sync", icon=Cloud, showIcon=false, detail=Badge("New"))
      FeatureList.Item(label="Export")

Verify that showing the first icon restores Cloud and its gap. The second row keeps Check. Reordering rows moves the badge with Sync. Changing density updates both rows without resetting their overrides. Document these edits together in the list's playground.
```
