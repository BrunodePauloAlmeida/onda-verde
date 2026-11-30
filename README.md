# Onda Verde

**Signal timing for a whole Rio corridor: a microscopic traffic simulator on the real street geometry, and an optimiser that finds cycle lengths, splits and offsets for green waves in both directions.**

Onda Verde ("green wave") takes a long urban corridor of Rio de Janeiro, such as Avenida Brasil (58.5 km through 26 bairros) or a shorter arterial, builds it from the City's street data, and simulates every vehicle on it: cars following each other, changing lanes, stopping at signals, and buses stopping at their stops. On top of the simulator sits an optimiser that retimes every signal on the corridor so that platoons of traffic meet green lights in both directions, and measures what that saves in delay and stops against a baseline timing. It is for traffic engineers, students and anyone curious about why some avenues flow and others stop at every corner. The simulator is written from scratch so that every model can be checked against its published behaviour.

## The hard problem

Four parts that must work together:

1. **Network from real geometry.** Turn street segments (`logradouro`) into a lane-level corridor model: carriageways, one-way directions, intersections, cross streets, turning movements, signal positions and bus stops. Signal locations and lane counts are not in the data, so they are inferred and documented.
2. **Microscopic simulator.** Every vehicle follows the Intelligent Driver Model, changes lanes with MOBIL, obeys signals (including amber and the decision to stop), and buses dwell at stops and merge back. Demand is synthetic: origin-destination flows by hour, entering at the corridor ends and the cross streets. Runs must be deterministic for a given seed.
3. **Signal timing optimisation.** For every intersection: cycle length, green splits per phase, and offsets between neighbouring signals, with a common cycle (or a set of sub-cycles) along the corridor. Bandwidth methods (MAXBAND-style mixed-integer programs) give green waves in both directions; simulation-based search then tunes the plan on total delay and stops, which bandwidth alone does not measure.
4. **Evaluation.** Many seeded runs per plan, with confidence intervals, so that an improvement is real and not noise.

## How it is checked

- **Webster on isolated intersections:** for a single signal with random arrivals, simulated average delay matches Webster's 1958 delay formula within a set tolerance across a range of degrees of saturation, and the delay-minimising cycle found by the simulator is close to Webster's optimum cycle (1.5L + 5) / (1 - Y).
- **Car-following against published behaviour:** with the published IDM parameters, the simulator reproduces the model's known results: equilibrium gap against speed, free-road acceleration, the deceleration profile when approaching a standing vehicle, and no collisions or negative speeds.
- **Delay and stops against the baseline:** on the chosen corridor, the optimised plan cuts total vehicle delay by at least 15% against the baseline timing, and cuts stops, measured over many seeded runs with confidence intervals.
- **Green-wave bandwidth:** the bandwidth in each direction is computed from the plan and confirmed in simulation by counting vehicles that cross the corridor without stopping.
- **Determinism:** the same seed, network and plan give bit-identical vehicle trajectories on every run.

## Data

From Data.Rio's master data (`datario.dados_mestres`), exported on 27 November 2026 and supplied as files by the user:

- `logradouro`: street segments with geometry, road class, one-way direction, speed and segment type (bridges, viaducts, tunnels, ramps).
- `bairro`: to report results per bairro along the corridor.
- `zoneamento_urbano` and `lote` (optional): land use along the corridor to shape the synthetic demand from cross streets.

Synthetic: traffic demand by hour, turning shares, signal locations and baseline timing plans, lane counts, and bus lines and stops. Details are in [docs/data.md](docs/data.md).

## Rules this project follows

- The simulator and optimiser are written from scratch with NumPy; no SUMO, VISSIM or traffic libraries.
- Every model is tested against its published formula or behaviour before it is used for optimisation.
- Every run takes a seed and is deterministic.
- The workspace desktop has no internet: data files are supplied by the user and kept out of git.

## Status

Starting point only. The plan is in [ROADMAP.md](ROADMAP.md) and the research behind it in [docs/research.md](docs/research.md).

## Built with

- Python 3.12 and NumPy for the simulator and optimiser
- FastAPI and Uvicorn for a browser view of the corridor, signals and time-space diagrams
- pytest

## Setup

```bash
python3.12 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
pytest
```

## License

MIT, see [LICENSE](LICENSE). Uses public data from the City of Rio de Janeiro via Data.Rio. Not affiliated with the City of Rio de Janeiro.
