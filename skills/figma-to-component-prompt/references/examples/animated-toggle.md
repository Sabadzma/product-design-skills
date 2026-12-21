# Animated toggle excerpt

Illustrative timeline data for a switch. The prototype resets automatically to replay the demonstration.

```markdown
Confirmed behavior — toggle only on user activation. Omit the prototype's automatic reset. Keep the accessible checked state synchronized with the selected value throughout playback.

Verified tracks from the sample motion reference, Switch 45:2. Delays are relative to activation.

| Transition | Layer | Property | From → to | Delay | Duration | Easing |
| --- | --- | --- | --- | --- | --- | --- |
| Off → On | Thumb | X offset | 0 → 16px | 0ms | 180ms | ease-out |
| Off → On | Check | Opacity | 0 → 1 | 80ms | 100ms | linear |
| On → Off | Check | Opacity | 1 → 0 | 0ms | 60ms | linear |
| On → Off | Thumb | X offset | 16 → 0px | 20ms | 120ms | ease-in |

Interruption is unspecified. Recommend reversing from current rendered values and cancelling pending tracks. With reduced motion, show the final state immediately.

Inspect playback in both directions. Toggle back before the delayed check appears and verify it stays hidden, the thumb returns to zero and the switch announces off. Repeat with reduced motion. Report any playback checks you could not perform.
```
