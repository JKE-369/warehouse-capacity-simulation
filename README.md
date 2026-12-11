# Warehouse Capacity Optimization: AnyLogic Discrete-Event Simulation

An automobile plant needs a high-bay buffer warehouse between the Body Shop and the Paint Shop. The buffer absorbs disruptions and restores the planned production sequence. If the warehouse is full, the Body Shop has to stop. The question: **how many storage spaces minimize total cost?**

- Storage space: €15,000 per space (one-time investment)
- Production stop: €400,000 per hour

Built as a group case study in Production Systems (M.Eng. Applied Artificial Intelligence for Digital Production Management, Deggendorf Institute of Technology, Campus Cham, summer semester 2026).

## Model

Discrete-event simulation in AnyLogic 8.9 with the Process Modeling Library:

```
Source → BodyHold → Warehouse (buffer) → PaintShop → Sink
```

- **Source:** releases 48,000 car bodies at their historical Body Shop exit times (one year of data).
- **BodyHold:** blocks the Body Shop while the warehouse is full.
- **Warehouse:** queue with capacity `warehouseCapacity`, ordered by planned sequence number.
- **PaintShop:** processing time + colour changeover + quality hold per body; suspended during recorded Paint Shop downtimes.
- **KPIs:** `capexCost = capacity × €15,000`, `downtimeCost = blocked hours × €400,000`, `totalCost = capex + downtime`.

## Data

The case study data is **not included** in this repository because it was provided for the course. The model expects it in AnyLogic's embedded database (`database/` next to the `.alp` file), with these tables:

| Table | Rows | Content |
|---|---|---|
| Production orders (planned) | 48,000 | VIN, planned sequence, model, colour |
| Body Shop output (actual) | 48,000 | exit time, cycle time, delays |
| Paint Shop input (actual) | 48,000 | processing, changeover and quality hold times |
| Downtime events | 42 | Body Shop and Paint Shop stops with reason |

## Experiments and results

A Parameter Variation experiment swept `warehouseCapacity` from 10 to 100 (step 10), followed by a fine scan from 60 to 70 (step 1). The lowest total cost in these runs was at **67 spaces (€2.62M: €1.01M investment + €1.61M downtime)**.

An independent replay of the data in Python supports this range: when bodies are released strictly in planned order, Body Shop blocking disappears at about 67–68 spaces.

## Known issues (next version)

- **Downtime cost mixes two causes.** Body Shop breakdowns from the data (13.4 h in total) and blocking caused by a full warehouse share one timer. The breakdowns do not depend on warehouse size and should be tracked separately, so the cost drop between 66 and 67 spaces is likely overstated.
- **Paint changeover is set to zero.** `paintChangeoverMin` is not mapped from the database, so the PaintShop `onEnter` code overwrites the changeover time with 0.
- **Different time windows** in the Simulation and Parameter Variation experiments.
- **Single deterministic run per capacity**, with no replications or sensitivity analysis on the cost rates yet.

## How to run

1. Open `WarehouseCapacityOptimization_Simulation.alp` in AnyLogic 8.9 or later (the free Personal Learning Edition works).
2. Provide the case study data: either place the AnyLogic database files in a `database/` folder next to the model, or import the four source tables (see Data) via the model's database import settings.
3. Run **Simulation** for a single capacity (default 67) or **ParametersVariation** for the capacity sweep and the cost chart.

## Team

Joel Kuriyen Elias, Anand Sajeev, Eziz Myradov and Ananya Udaya Kumar Dambe. Supervised by Prof. Dr.-Ing. Sebastian Grundstein.
