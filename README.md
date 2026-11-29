# Plant Layout Improvement of a Metal Packaging Factory (CRAFT, Excel)

Mini project for the **Industrial Plant Layout Planning** course, Department of Industrial Engineering, **Sharif University of Technology**.

We analysed the layout of a metal-packaging plant (cans, large tins and lids for the food industry) that we visited, and proposed a low-cost improvement using a CRAFT-style approach in Excel. The full report is written in Persian; this page summarises it in English.

## Result at a glance

| | Current layout | Proposed layout |
|---|---|---|
| Total transport moment (flow x distance) | 25,804.61 | 25,459.33 |
| Change | | **-345.28 (about -1.34 %)** |

Main change: swap **sheet cutting (dept. 9)** and **glass-jar lid production (dept. 10)**, so cutting sits closer to can-end production, with no change to the other departments.

> Flow values are engineering estimates (no forklift trip logs were available), so the percentage is an indicative comparison between layouts, not a measured saving.

## Layouts

**Current layout**

![Current layout](figures/layout-current.png)

**Proposed layout** (departments 9 and 10 swapped)

![Proposed layout](figures/layout-proposed.png)

### Department legend

| No. | Department | Excel code |
|---|---|---|
| 1 | Maintenance | A |
| 2 | Can-end (top and bottom) production | B |
| 3 and 4 | Coating and lacquering, set 1 | C |
| 5, 6, 7 | Can body making and assembly | E |
| 8 | Quality control | F |
| 9 | Sheet cutting | G |
| 10 | Glass-jar lid production | H |
| 11 and 12 | Coating and lacquering, set 2 | D |
| 13 | Temporary storage | I |
| 14 | Square tin production | J |
| 15 | Leak test | K |
| 16 | Office | L |
| - | Main warehouse | M |

## Problem
The plant has fixed heavy machinery. The coating and printing area works as a job shop, while can and lid production are product-type lines. Sheets pass through coating twice (base coat, then printing and final lacquer) with a stop in temporary storage in between, so material moves back and forth between the two coating sets. Most transport is by forklift and pallet jack. Earlier expansions were made by adding machines wherever space was free, and two more are planned (a 1 kg can line and an easy-open lid line).

## Approach
1. Described the plant: products, manufacturing technology, production type, current layout.
2. Evaluated it against three principles: minimising backtracking in material flow, minimising material-handling moment, and expandability.
3. Chose an improvement-type method (new CRAFT), because the plant already exists and machinery is mostly fixed.
4. Built a **from-to chart** of approximate daily handling trips between 13 departments, following the real process route, line capacities, batch sizes and information from plant staff.
5. Computed a **distance matrix** from department centroids read off the floor plan (rectilinear distance, pixels converted to metres).
6. Computed total **transport moment** = sum of (flow x distance) before and after the proposed swap.

## Proposals
- **Layout change:** swap departments 9 and 10 (accepted, since the moment decreases).
- **Material flow:** assign each order to one coating set from the start to limit transfers between sets 3-4 and 11-12; define fixed hand-over points between coating, cutting and destination lines.
- **Expansion:** extend the can-body and assembly area for the 1 kg line; reserve space and utilities next to can-end production for the easy-open lid line.

## Moment matrices (rows = from, columns = to, Excel codes)

Current layout, total 25,804.6:

![Moment matrix, current](figures/moment-matrix-current.png)

Proposed layout, total 25,459.3:

![Moment matrix, proposed](figures/moment-matrix-proposed.png)

## Repository contents
| Path | Description |
|---|---|
| `report/Mini-Project-Report-fa.pdf` | Full project report (Persian) |
| `data/CRAFT-calculations.xlsx` | Coordinates, distance matrix, flow and moment calculations (Excel formulas) |
| `figures/` | Floor plan, current and proposed layouts, moment matrices |

## Tools
Microsoft Excel (formulas for coordinates, distances and moment).

## Team
Sharif University of Technology, Department of Industrial Engineering

- Raha Sajjadifar
- Aylin Ayati
