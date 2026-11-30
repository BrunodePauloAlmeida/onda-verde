# Roadmap

## Where this is going

A tool that takes a Rio corridor from the City's street data, simulates every vehicle on it, and produces a signal timing plan with green waves in both directions that measurably cuts delay and stops, with each model in the simulator checked against its published behaviour. Each 8-hour session should move one phase forward; the whole project is many sessions.

## Constraints

- No internet on the workspace desktop: data files are supplied by the user and kept out of git in `data/`.
- Synthetic data where real data does not exist: demand, signals, lanes, buses.
- Simulator and optimiser written from scratch with NumPy.
- Every run is seeded and deterministic.

## Phases

### 1. Corridor from street data
- [ ] Load `logradouro`, select a corridor by street, build carriageways and links
- [ ] Find intersections, grade-separated sections and ramps
- [ ] Infer lanes, signal positions and bus stops; write the inference report

### 2. Car-following
- [ ] IDM on a single lane with a fixed time step and a seeded run
- [ ] Tests against published behaviour: equilibrium gap, free acceleration, approach to a standing vehicle, no collisions or negative speeds
- [ ] Platoon and stop-and-go wave tests on a ring road

### 3. Signals and isolated intersections
- [ ] Fixed-time signals with phases, amber and all-red; stop-or-go decision at amber
- [ ] Poisson arrivals; delay and stop measurement per vehicle
- [ ] Webster test: simulated delay against the formula across degrees of saturation, and the delay-minimising cycle against Webster's optimum

### 4. Full corridor simulation
- [ ] Lane changes with MOBIL, turning movements and cross-street traffic
- [ ] Buses with stops, dwell times and merging
- [ ] Synthetic hourly demand; whole-corridor run with timing

### 5. Optimisation
- [ ] Bandwidth formulation (MAXBAND-style) for common cycle and offsets in both directions
- [ ] Splits per intersection from flow ratios
- [ ] Simulation-based search on total delay and stops, starting from the bandwidth plan
- [ ] Baselines: uncoordinated fixed timing, and Webster timing per intersection

### 6. Evaluation and viewer
- [ ] Many seeded runs per plan, confidence intervals, per-bairro reports
- [ ] Browser view: corridor map, signal states, time-space diagrams with the green bands

## Done means

- On isolated intersections, simulated average delay is within 10% of Webster's formula for degrees of saturation from 0.3 to 0.9.
- With the published IDM parameters, the simulated equilibrium gap matches the model's analytic equilibrium (s0 + vT) / sqrt(1 - (v/v0)^δ) within 1% at every tested speed, and zero collisions or negative speeds occur in 1,000 seeded corridor runs.
- On a corridor of at least 20 signalised intersections, the optimised plan cuts total vehicle delay by at least 15% against the baseline timing, with the 95% confidence interval of the improvement above 10% over 30 seeded runs.
- Stops per vehicle along the corridor fall by at least 20% against the baseline.
- The same seed, network and plan give bit-identical trajectories on every run.
- One simulated peak hour on the full corridor runs in under 2 minutes on the workspace desktop.

## Open decisions

- Which corridor first: a stretch of Avenida Brasil with at-grade crossings, or a fully signalised arterial.
- Whether to write a branch-and-bound solver for the bandwidth program or add SciPy's MILP solver as a dependency.
- Time step length and update scheme (Euler or ballistic).
- How buses are given priority, if at all.

## Later

- Actuated and adaptive signals.
- Transit signal priority for BRT and bus lines.
- Networks of corridors with shared intersections.
