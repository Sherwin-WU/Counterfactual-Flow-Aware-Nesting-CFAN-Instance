# How the 810 main instances were constructed

## Scope and provenance

These synthetic instances represent a panel furniture workflow in which several orders may share a sheet, parts from one order may leave cutting at different times, and the last part determines order completion. This production setting motivates the sequence of operations. The dimensions, processing constants, machine counts, eligibility model, arrival process and due date rules are benchmark assumptions. The calibration used simulated workloads and reference schedules. No measured factory orders, fitted industrial cycle times or plant validation are claimed.

The main design crosses four three-level factors. Each of the 81 conditions has ten replicates numbered 0 through 9. Each instance has 24 orders and 432 rectangular parts. The separate deterministic micro instances are for checking the model and follow their own settings.

| Factor | Levels 1, 2 and 3 | Interpretation |
|---|---|---|
| A | 0.60, 0.80, 0.95 | Target nominal downstream load |
| B | 5.6, 2.9, 1.7 | Multiplier for the time allowance relative to the order's isolated reference span |
| C | 0.15, 0.40, 1.10 | Lognormal dispersion parameter for order workload multipliers |
| D | [0.10, 0.30], [0.40, 0.60], [0.90, 1.00] | Uniform sampling intervals for the concentration of geometry classes within orders |

A is a design target. The realized utilization of each machine depends on the actual workload and schedule. C was calibrated against the coefficient of variation of downstream order workload. D controls the association between orders and shapes while keeping the global class counts fixed. Its intervals were selected using pilot comparisons of material utilization when packing parts jointly and when packing each order separately. The pilot used the candidate generator. The per-instance reference packing diagnostic uses a simpler shelf heuristic, so the two statistics have distinct meanings. Individual instances can overlap across factor levels.

## Seeds and sampling order

The formal seed identifies an entire instance. Keep it as an exact unsigned 64-bit integer, or as its decimal text when sharing it. Floating-point conversion can change its value. Replicate numbers alone do not identify a common set of parts across conditions.

The derivation below uses `D` to mean a seed function. It joins the decimal integer or text arguments with a vertical bar, encodes the result as UTF-8, computes an eight-byte BLAKE2b digest, and interprets the bytes as an unsigned little-endian integer. The random streams use NumPy's `default_rng`. For example, the formal seed of condition `A1-B1-C1-D1`, replicate 0, is `14364145482463566465`.

```text
formal         = D(20260805, "stage5_main", condition, replicate)
base           = D(formal, "stage5", "structure")
concentration  = D(base, C_level, D_level, "d-concentration")
structure      = D(base, C_level, D_level, "structure")
parts_stream   = D(structure, "structure")
instance       = D(formal, "stage5", "instance")
arrival_stream = D(instance, "arrivals")
```

## Geometry and processing

All parts use one sheet type. A full sheet measures 2,440 × 1,220 mm. A 10 mm margin on every edge leaves 2,420 × 1,200 mm for placement. Orthogonal rotation is permitted. A 3.2 mm kerf separates parts. Length and width are sampled uniformly from the following fractions of the usable dimensions, then rounded to the nearest 5 mm with lower bounds of 180 and 120 mm respectively.

| Class | Length fraction | Width fraction |
|---|---|---|
| G1 | 0.45–0.75 | 0.12–0.25 |
| G2 | 0.20–0.40 | 0.35–0.55 |
| G3 | 0.25–0.50 | 0.20–0.40 |
| G4 | 0.10–0.25 | 0.10–0.25 |


