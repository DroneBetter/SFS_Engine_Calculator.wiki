This page's contents supersede both [[Optimum and Maximum Profitable Fuel Mass]] and [[Optimal engine:payload proportion for given gravity]].

***

**These equations don't account for atmospheric drag or the change in gravity over operation, those have to be approximated manually, and they only work for flying directly upwards.**

The equation for a stage's delta-v per total mass is: `y=(i*ln((z+m*x+1)/(z/10+m*x+1))-9*g*z/(10*c*x))/(z+m*x+1)`

Where `g` is the gravity undergone, `x` is the number of engines, `z` is the number of tonnes of initially-full fuel tanks, `i` is the given engine type's impulse, `m` is per-engine mass, `c` is per-engine consumption. This works where the current stage's payload mass (including the mass of all subsequent stages) is 1, so for a candidate x and z pair you must divide them by the payload mass.

Explanation: `i*ln((z+m*x+1)/(z/10+m*x+1))` is the Tsiolkovsky rocket equation, accounting for engines and the tenth of fuel tank mass in the dry mass denominator in the natural logarithm. It yields the delta-v from propulsion alone. `-9*g*z/(10*c*x)` subtracts gravity times the operation duration (nine tenths of fuel tank mass divided by consumption rate). `/(z+m*x+1)` divides by total initial mass, which affects prior stages (increasing a stage's mass enough to double its parent stage's payload requires doubling all prior stages' masses, there is a tradeoff which becomes unprofitable).

This equation can be applied with parameters of one of the seven different engines (though RCS thrusters can never practically exceed Kolibris), but for a given engine, finding the x and z pair that yield the maximum y is difficult to achieve algebraically, because instances of both variables exist inside a logarithm and in the denominator. Mathematica says it can't solve the equation with its current means.

However, using the [Newton-Raphson method](https://en.wikipedia.org/wiki/Newton's_method) in Mathematica, a convergent series can be found, with accuracy depending on the number of iterations it computes, its inaccuracy quickly falling beneath the granularity of Spaceflight Simulator itself.

In these series, impulse and consumption aren't used, because they only yield conversion factors for the ratio that don't change the x and z position of the maximum, but thrust is `t`.

`x'=x+((m*x+z+1)*(10*m*x+z+10)*(90*t*x*z+(10*m*x+z+10)*(9*g*z*(m*x+z)-10*t*x*(m*x+z)*ln(10*(m*x+z+1)/(10*m*x+z+10)))))/(90*t*z*(20*m^2*x^2+2*m*x*(11*z+10)+z*(2*z+11)))`

`z'=z-((1+z+m*x)*(10+z+10*m*x)^2*(9*(1+m*x)*(g-10*t*x/(10+z+10*m*x))+10*t*x*ln(10*(1+z+m*x)/(10+z+10*m*x))))/(90*t*x*(1+m*x)*(11+2*z+11*m*x))`