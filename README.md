# Counterfactual Flow-Aware Nesting (CFAN) – Benchmark Instances

This repository provides the benchmark instances and supporting data-reading utilities for the following research:

**Counterfactual Flow-Aware Nesting: Learning Candidate-Specific Downstream Value for Material-Efficient Multi-Stage Production**

## 1. Overview

This study investigates the Demand-Flow-Driven Nesting Problem (DFDNP) in make-to-order multi-stage production systems, motivated by the manufacturing processes of panel furniture.

Nesting decisions determine which parts are released simultaneously for downstream processing, thereby influencing order completion and tardiness. The proposed Counterfactual Flow-Aware Nesting (CFAN) framework incorporates downstream production consequences into online nesting decisions whilst maintaining material efficiency.

The benchmark instances are publicly available to facilitate reproducibility, comparative evaluation and further research on nesting optimisation and production scheduling.

## 2. Benchmark Instances

The benchmark comprises 810 synthetic instances generated using a full factorial experimental design with four factors, each at three levels.

| Factor | Description | Levels |
|--------|-------------|--------|
| A | Production load | 3 |
| B | Due-date tightness | 3 |
| C | Workload heterogeneity | 3 |
| D | Nesting compatibility | 3 |

The experimental design covers 81 operating conditions, with 10 independent instances per condition.

| Specification | Value |
|---------------|-------|
| Main benchmark instances | 810 |
| Operating conditions | 81 |
| Instances per condition | 10 |
| Orders per instance | 24 |
| Parts per instance | 432 |
| Stock-sheet dimensions | 2440 × 1220 mm |
| Processing stages | Cutting, edge banding and drilling |

An additional set of 10 deterministic small-scale instances is provided for mathematical model verification.

## 3. Repository Contents

| File | Description |
|------|-------------|
| `CFAN_instances_v1.zip` | Complete synthetic benchmark dataset |
| `read_example.py` | Python example for loading and checking benchmark instances |
| `README.md` | Repository documentation |

The benchmark archive contains the following files.

| File | Description |
|------|-------------|
| `instances.csv` | Instance identifiers, experimental factors and random seeds |
| `orders.csv` | Order release times and due dates |
| `parts.csv` | Part dimensions and processing requirements |
| `machines.csv` | Machine configurations |
| `processing.csv` | Machine eligibility and processing times |
| `parameters.csv` | Instance generation parameters |
| `settings.json` | Common production system settings |
| `fields.csv` | Data dictionary and measurement units |
| `DESIGN.md` | Instance generation procedures and assumptions |
| `micro/` | Small-scale instances for model verification |
| `SHA256SUMS.txt` | File integrity checksums |

## 4. Getting Started

### Requirements

- Python 3
- No additional Python packages are required.

### Loading an Instance

Download `CFAN_instances_v1.zip` and `read_example.py` into the same directory and execute the following command:

```bash
python read_example.py CFAN_instances_v1.zip A1-B1-C1-D1__r00
```

The script reads the specified instance directly from the compressed archive and verifies the basic data structure and machine eligibility.

Alternatively, an instance can be loaded in Python using:

```python
from read_example import read_instance

data = read_instance(
    "CFAN_instances_v1.zip",
    "A1-B1-C1-D1__r00"
)

print(data["instances"][0])
print(data["orders"][0])
print(data["parts"][0])
```

## 5. Data Description

All benchmark instances are synthetically generated with reference to the production characteristics of panel furniture manufacturing. No confidential industrial data or actual customer orders are included.

- All processing times are expressed in minutes.
- All geometric dimensions are expressed in millimetres.
- Machine eligibility is specified for each downstream operation.
- Detailed generation procedures and parameter settings are provided in the benchmark archive.

## 6. Research Applications

The benchmark instances may support further research in the following areas:

- Two-dimensional nesting and cutting optimisation
- Integrated nesting and production scheduling
- Dynamic multi-stage production scheduling
- Learning-assisted production optimisation
- Counterfactual decision evaluation
- Material efficiency and order fulfilment

## 7. Citation

If you use these benchmark instances in your research, please cite the associated paper:

> Counterfactual Flow-Aware Nesting: Learning Candidate-Specific Downstream Value for Material-Efficient Multi-Stage Production.

Full bibliographic information will be updated upon publication.

## 8. Contact

For questions, suggestions or research collaborations, please contact the authors or open an issue in this repository.
