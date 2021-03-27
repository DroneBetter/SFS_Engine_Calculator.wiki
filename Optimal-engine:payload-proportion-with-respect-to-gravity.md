(Warning: These equations should only be used as a rough reference, they assume gravity and payload mass are static and don't account for atmospheric drag (but this doesn't apply on Mercury, the moon, Phobos, Deimos, Io, Ganymede and Callisto, it's accurate for them).)

Key: m is engine mass, t is engine thrust, f is fuel consumption, g is gravity undergone.

A stage's total upwards acceleration when there are x engines per tonne of payload is `y=((x*t)/(x*m+1)-(g/9.8))/(x*f)`.

The numerator is the total thrust (`x*t`) per mass (`x*m+1`) minus gravity (`g/9.8`, because thrust is measured in g's exerted times mass but gravity is measured in m/s^2), for the total acceleration, the denominator is the rate of fuel consumption.

For given m, t, f and g, the highest y value is `sqrt(5)*(5*g*m-49*t)^2/(49*f*(5*sqrt(5)*g*m+70*sqrt(g*m*t)+49*sqrt(5)*t))`.

The corresponding x value is `(-5*g*m-7*sqrt(5*g*m*t))/(5*g*m^2-49*m*t)`.

Thus, engines in optimal proportions can be compared with each other across planets.