# Plant-Layout-Project |Plant Layout Improvement of a Metal Packaging Factory (CRAFT, Excel)
Mini project for the Industrial Plant Layout Planning course, Department of Industrial Engineering, Sharif University of Technology.

We analysed the layout of a metal-packaging plant (cans, tins and lids for the food industry) that we visited, and proposed a low-cost improvement using a CRAFT-style approach in Excel.

## Problem
The plant has fixed heavy machinery. Materials move back and forth between some departments, a few high-traffic departments are far apart, and planned expansions (a 1 kg can line and an easy-open lid line) are not reflected in the layout.

## Approach
1. Described the plant: products, technology, production type, current layout.
2. Evaluated it against three principles: minimising backtracking, minimising material-handling moment, and expandability.
3. Chose an improvement-type method (new CRAFT), since the plant already exists.
4. Built a from-to chart of daily handling trips between 13 departments (engineering estimates, because no trip logs were available).
5. Computed a distance matrix from department centroids on the floor plan (rectilinear distance).
6. Compared total transport moment before and after the change.

## Results
- Main change: swap sheet cutting (dept. 9) and glass-jar lid production (dept. 10).
- Transport moment: 25,804.61 to 25,459.33 (-345.28, about -1.34%).
- Also proposed: assign each order to one coating set, and define fixed hand-over points.
- Expansion: extend the can-body area for the 1 kg line; reserve space near can-end production for the easy-open lid line.

Note: flow values are estimates, so the percentage is an indicative comparison, not a measured saving.

## Contents
- report/Mini-Project-Report-fa.pdf : full report (Persian)
- data/CRAFT-calculations.xlsx : coordinates, distances, flows and moment (Excel formulas)
- figures/factory-floor-plan.jpg : floor plan used for measurements

## Authors
Raha Sajjadifar, Aylin Ayati - Sharif University of Technology
