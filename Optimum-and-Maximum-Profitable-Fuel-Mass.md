Disclaimer: These equations are only calculated in the Scratch version, currently, because they assume constant gravity and no atmospheric drag. The Python version doesn't assume these, so it would have to use trial-and-error to find the values.

**Optimum fuel mass** is the threshold at which any additional fuel is detrimental to delta-v, because the extra thrust in each frame before it's consumed is outweighed by the extra gravity throughout the additional operation time.

It can be calculated by `thrust/gravity-(nonfuel)`, because thrust is total liftable mass at Earth surface gravity, but liftable mass is inversely proportional to gravity, and optimum fuel mass is as much as possible without causing initial downwards acceleration.

**Maximum profitable fuel mass** is the threshold at which the total acceleration throughout operation is zero, because the upwards acceleration below the optimum fuel mass is equal to the downwards acceleration above it.

It can't be computed exactly in a single equation (because doing so would require the uncomputable [[Lambert W function|https://Wikipedia.org/wiki/Lambert W function]]), but the simplest iterative equation is `fuel’= thrust * ln[(f+nonfuel)/nonfuel]/gravity` (add `fuel/10` to the second nonfuel if finding optimum fuel tank mass instead). Iterate it ~32 times (depending on desired accuracy but should be much more than sufficient for SFS), beginning at a nonzero value.

They're only intended to be useful metrics when pointing directly upwards, they may not be as useful when the craft is at an angle.

Neither statistics are applicable when gravity is 0 (as in orbital stages), because change in velocity throughout operation from gravity, and its derivative, are both zero and are never met by the Tsiolkovsky rocket equation's output.