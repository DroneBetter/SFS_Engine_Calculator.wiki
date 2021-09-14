**Warning: These equations only generate upper limits, they don't account for atmospheric drag beneath Karman line (but it doesn't apply on Mercury, the moon, Phobos, Deimos, Io, Ganymede and Callisto) and assume gravity and payload mass are static.**

These equations yield optimal quantities of engines per tonne of payload, solving the continuous problem of momentary Spaceflight Simulator engine selection. The calculator itself solves for the discrete one.

Key: g is gravity undergone. Per engine, m is mass, t is thrust, f is fuel consumption.

A stage's total upwards acceleration when there are x engines per tonne of non-engine (payload and fuel) is `y=(x*t/(x*m+1)-g/9.8)/(x*f)`.

The numerator is the total thrust (`x*t`) per mass (`x*m+1`) minus gravity (`g/9.8`, because thrust is measured in g's exerted times mass but gravity is measured in m/s^2), for the total acceleration, the denominator is the rate of fuel consumption. It simplifies to `y=(-g/(9.8*x)+t/(1+m*x))/f`.

For given g and engine m, t and f, the highest y value is `(5*g*m+49*t-14*sqrt(5*g*m*t))/(49*f)`.

The corresponding x value is `(5*g)/(7*sqrt(5*g*m*t)-5*g*m)`.

However, this only works if engines' masses have no bearing on prior stages' efficiency (which only applies in launch stages or if using cheats). To maximise delta-v for a given total mass (including engines), the equation solved for its positive local maximum should be divided by `x*m+1`, making the optimal x value `-10*g/(15*g*m-sqrt((5*g*m)*(5*g*m+392t)))`, and the highest y value `(5*g*m-49*t)*(3*s-196*t-10*g*m)/(49*f*(s+196*t))` for `s=sqrt((5*g*m)*(5*g*m+392t))-5*g*m`, but it would be easier to substitute optimal x into the y for given x one.

Here's a [Desmos graph](https://www.desmos.com/calculator/sx3vapxqrl) of delta-v per fuel with respect to gravity, you can see where each engine surpasses each other and the maximum gravity each at optimal proportions can counter, and here's [another graph](https://www.desmos.com/calculator/dhzgioyulw) but efficiency is multiplied by gravity, so they're still comparable on the Y axis and more intelligible (less squashed together from being initially near-reciprocal).