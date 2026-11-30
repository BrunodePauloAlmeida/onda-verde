# Research notes

Facts checked on 30 November 2026. Numbers below come from the named sources; anything not found there is left out.

## Intelligent Driver Model (car-following)

- Proposed by Martin Treiber, Ansgar Hennecke and Dirk Helbing in 2000 (Physical Review E 62(2), 1805-1824).
- The acceleration is a free-road term plus an interaction term with the leading vehicle, using a desired gap s* that grows with speed and with the approach rate.
- Parameters of the original calibrated model: desired speed v0 = 30 m/s, safe time headway T = 1.5 s, minimum gap s0 = 2 m, maximum acceleration a = 0.73 m/s², comfortable deceleration b = 1.67 m/s², acceleration exponent δ = 4.
- Even with a simple first-order (Euler) update, the model does not show unrealistic results such as negative speeds or vehicles sharing the same space; higher-order schemes give more accurate propagation of traffic waves.
- Consequence for this project: these parameters are the reference set for the car-following tests; urban runs use a lower desired speed from `velocidade_kmh`.

Sources: Wikipedia, "Intelligent driver model" (en.wikipedia.org/wiki/Intelligent_driver_model), citing Treiber, Hennecke and Helbing (2000).

## MOBIL (lane changes)

- MOBIL ("Minimizing Overall Braking Induced by Lane Changes") derives lane-changing rules from any car-following model, using the accelerations that model gives.
- A safety criterion rules out lane changes that would be critical or cause collisions. An incentive criterion weighs the driver's own gain against the effect on others, with a politeness factor ranging from purely selfish to cooperative.

Sources: M. Treiber and A. Kesting, "Modeling Lane-Changing Decisions with MOBIL", in Traffic and Granular Flow '07, Springer, pp. 211-221 (ideas.repec.org/h/spr/sprchp/978-3-540-77074-9_19.html).

## Webster's cycle length and delay

- Webster (1958) proposed an equation for the cycle length that minimises vehicle delay: C0 = (1.5 L + 5) / (1 - Σ y_i), where L is the total lost time per cycle in seconds (usually the sum of the intergreen periods) and y_i is the ratio of design flow to saturation flow for the critical approach of each phase. In practice the result is rounded up to a multiple of 5 seconds.
- Webster's average delay per vehicle has three terms: d = C(1 - λ)² / [2(1 - λx)] + x² / [2q(1 - x)] - 0.65 (C/q²)^(1/3) x^(2 + 5λ), where C is the cycle length, λ the green ratio, x the degree of saturation and q the flow. The first term is delay for uniform arrivals, the second the extra delay from random arrivals, the third an empirical correction that Webster found to be between 5 and 15 percent of the total. In practice the third term is often dropped and the first two are multiplied by 0.9.
- Consequence for this project: the isolated-intersection test compares simulated delay with this formula for Poisson arrivals, below saturation (x < 1), where the formula applies.

Sources: University of Idaho NIATT signal timing lab manual, "Cycle Length Determination" (webpages.uidaho.edu/niatt_labmanual); Wikibooks, "Fundamentals of Transportation/Traffic Signals"; A. P. Akgungor and A. G. R. Bullen, "Analytical Delay Models for Signalized Intersections" (copy at nacto.org).

## Bandwidth maximisation for green waves

- Little (1966) formulated signal synchronisation along an artery as a mixed-integer linear program: choose a common cycle length, speeds between signals and each signal's offset to maximise the combined green bandwidth in both directions, given red-green splits, cycle limits, speed limits and limits on speed changes. The paper solves it by branch-and-bound over ordinary linear programs and works through a 10-signal artery and a 7-signal network.
- MAXBAND, the later program for arteries and triangular networks, builds on this formulation.
- Consequence for this project: bandwidth gives a starting plan; it does not measure delay or stops, so simulation-based search refines the plan.

Sources: J. D. C. Little, "The Synchronization of Traffic Signals by Mixed-Integer Linear Programming", Operations Research 14(4), 568-594, 1966 (ideas.repec.org/a/inm/oropre/v14y1966i4p568-594.html); TRID record "MAXBAND: A Program for Setting Signals on Arteries and Triangular Networks" (trid.trb.org/view/172891, title only).

## The corridor

- Avenida Brasil is 58.5 km long and runs through 26 bairros of Rio de Janeiro. It was first proposed in 1939 and opened seven years later.

Sources: Wikipedia, "Avenida Brasil (Rio de Janeiro)" (en.wikipedia.org/wiki/Avenida_Brasil_(Rio_de_Janeiro)).
