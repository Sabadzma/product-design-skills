# Interactions and motion

Read prototype reactions (for example, get_interaction_context) and inspect timeline tracks recursively where available (for example, get_motion_context). Check relevant nested instances and destination nodes. Follow detailed records when summaries omit timing or guards. Compare matching source and destination layers. A change in position between screenshots establishes neither duration nor easing.

For each interaction record trigger, source state, conditions, action, destination, and what happens on cancellation or interruption. Distinguish component behavior from navigation owned by the consumer and from demonstration loops, pauses and resets.

Trace what changes on the target and its siblings. Separate visual feedback, persistent state and business effects. A nested prototype may flip its own Active flag without enforcing the group's selection rule. Check reselection, event ownership and cancellation against usage and confirmed decisions. State the observed action, intended outcome and any departure once. Preserve compatible timing and feedback. Never infer a production state model solely from prototype wiring.

For overlapping tracks, use one row per segment. Keep entry and exit separate.

| Transition | Layer | Property | From → to | Start or delay | Duration | Easing |
| --- | --- | --- | --- | --- | --- | --- |

Include exact units, timeline origin, keyframe offsets, transform origins, repeats, direction and synchronization where specified. Preserve independent tracks. State which values are unknown. Label motion inferred from playback or suggested from project conventions as estimates or recommendations.

Specify the expected final visual and semantic state after rapid reversal, cancellation or completion. Recommend reduced motion that preserves feedback. Require actual playback checks for both directions, interruption and reduced motion. Report unavailable playback separately from code inspection.

See the [animated toggle example](examples/animated-toggle.md) for asymmetric tracks.
