# Data

The street geometry comes from the City of Rio de Janeiro's master data published on Data.Rio (BigQuery dataset `datario.dados_mestres`), exported on 27 November 2026. The CSV files are supplied by the user, placed in `data/` (ignored by git), and stay out of the repository until their license is recorded here.

## logradouro (132,000 street segments)

| Column | Used for |
|---|---|
| `id_trecho` | Link id in the corridor model |
| `id_logradouro`, `nome_completo`, `tipo_logradouro_abreviado` | Selecting the corridor (all segments of one street) and naming cross streets |
| `id_bairro`, `nome_bairro` | Reporting results per bairro |
| `hierarquia` | Which cross streets get signals (Arterial and Coletora crossings first) and default lane counts |
| `sentido_unico` | Direction of each carriageway: `B` both ways, `FT`/`TF` one way, `N` no vehicles (excluded) |
| `velocidade_kmh` | Desired speed for car-following |
| `tipo_trecho` | Viadutos, Pontes, Túneis and Alças e Retornos: grade-separated parts with no signal; ramps as merges and diverges |
| `comprimento_m` | Link lengths, checked against the geometry |
| `geometry_wkt` | LINESTRING geometry: positions along the corridor, intersection detection, stop lines |

Known gaps:
- No lane counts, no signal locations, no signal plans, no turning lanes and no bus stops. These are synthetic, inferred from road class and intersection type, and listed in a generated report so they can be replaced if real data is supplied.
- `velocidade_kmh` is 0 (not set) for 20,004 segments and `hierarquia` is empty for 30,617; defaults by road class and segment type are used.
- Divided carriageways may appear as two parallel one-way segments or as one two-way segment; the corridor builder must handle both.
- Intersections are not given as nodes; they are found from shared endpoints and crossings, and grade separation from `tipo_trecho`.

## bairro (167)

Names and polygons, to report delay and stops per bairro along the corridor.

## Optional: land use along the corridor

`lote` (id_lote, id_trecho, area) and `zoneamento_urbano` (zone rules) can weight how much synthetic demand each cross street generates. Not needed for the first versions.

## Synthetic data

- Demand: origin-destination flows by hour between corridor ends and cross streets, with turning shares, drawn from a seeded generator.
- Signal locations, phases and the baseline timing plan (a fixed cycle with equal splits and no coordination, and a second baseline with Webster timing per intersection).
- Bus lines, stops, headways and dwell times.
