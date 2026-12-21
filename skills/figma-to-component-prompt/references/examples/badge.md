# Badge handoff

Illustrative project and design identifiers. The user approved the change and asked to skip plan approval.

The existing Badge supports the required layout. The component set adds one tone. No reactions or timeline tracks were found in the inspected variants.

## Session — Badge

```markdown
Extend the existing Badge with a success tone for static status text. The user confirmed that the neutral default stays unchanged. No new component or interaction is needed.

Verified in the sample design system, Badge set 12:4, success variant 12:8, and ui/Badge.tsx. The variant uses the existing label typography, pill radius and 8px horizontal padding. Map Surface/Success and Text/Success to their theme aliases --surface-success and --text-success in ui/theme.css. Keep width content-sized.

Map Tone (Neutral by default, Success added) to tone ("neutral" by default, add "success"). Keep Label editable through the existing text child so current callers keep working. Show <Badge tone="success">Ready</Badge> beside the neutral example in the existing story.

Check current sources and use the assigned workspace. The plan is approved. Raise only new material conflicts with a recommended resolution. Implement and test the tone, compare both themes against the variant, and check that omitting tone still renders neutral. Run the project's type check and tests. Report changes, results, unrun checks and visual differences.
```
