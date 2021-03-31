(Warning: These equations should only be used as a rough reference, they assume gravity and payload mass are static and don't account for atmospheric drag (but this doesn't apply on Mercury, the moon, Phobos, Deimos, Io, Ganymede and Callisto, it's accurate for them).)

Key: m is engine mass, t is engine thrust, f is fuel consumption, g is gravity undergone.

A stage's total upwards acceleration when there are x engines per tonne of payload is `y=((x*t)/(x*m+1)-(g/9.8))/(x*f)`.

The numerator is the total thrust (`x*t`) per mass (`x*m+1`) minus gravity (`g/9.8`, because thrust is measured in g's exerted times mass but gravity is measured in m/s^2), for the total acceleration, the denominator is the rate of fuel consumption.

For given m, t, f and g, the highest y value is `sqrt(5)*(5*g*m-49*t)^2/(49*f*(5*sqrt(5)*g*m+70*sqrt(g*m*t)+49*sqrt(5)*t))`.

The corresponding x value is `(-5*g*m-7*sqrt(5*g*m*t))/(5*g*m^2-49*m*t)`.

However, this only works if engines' masses have no bearing on prior stages' efficiency (which only applies in launch stages or if using cheats). To maximise delta-v for a given total mass (including engines), the equation solved for its positive local maximum should be divided by `x*m+1`, making the optimal x value `(-15*g*m-sqrt(5*g*m)*sqrt(5*g*m+392*t))/(4*(5*g*m^2-49*m*t))` and the highest y value the output of [this equation](https://www.wolframalpha.com/input/?i=solve+y%3D%28%28x*t%29%2F%28x*m%2B1%29-%28g%2F9.8%29%29%2F%28x*f*%28x*m%2B1%29%29+for+x%3D%28-15*g*m-sqrt%285%29*sqrt%285*g%5E2*m%5E2%2B392*g*m*t%29%29%2F%284*%285*g*m%5E2-49*m*t%29%29), but it would be easier (and likely faster) to substitute optimal x into the y for given x one.

Here's a [Desmos graph](https://www.desmos.com/calculator/gij1bhtegj) of delta-v per fuel with respect to gravity, you can see where each engine surpasses each other and the maximum gravity each at optimal proportions can counter, you could even make multiple copies and compare engines against each other, and here's [another graph](https://www.desmos.com/calculator/dhzgioyulw) but efficiency is multiplied by gravity, so they're still comparable on the Y axis and more intelligible (less squashed together from being initially near-reciprocal), but can't be compared across the X axis (because delta-v can't increase with gravity).