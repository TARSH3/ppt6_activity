# PPT6 Activity — World Happiness Report Color Scales

**Course:** Visualization of Data, Understanding and Interpretation (UE24CS342AA9)
**Dataset:** World Happiness Report 2015 (`ppt6_2015.csv`) — 158 countries, 11 columns

## Overview
A 40-minute sprint applying color scale principles (sequential, qualitative, diverging, accent) to the 2015 World Happiness data.

## Tasks Completed
| Task | Description |
|---|---|
| Task 1 | Sequential colormap (`Blues`) encoding GDP per Capita on bar chart |
| Task 2 | Region × Factor heatmap with `YlOrRd` sequential colormap |
| Task 3 | Qualitative color scale with `tab10` — equal-weight region colors |
| Task 4 | Diverging scale (`RdBu_r` + `TwoSlopeNorm`) centered at zero for Freedom deviation |
| Task 5 | Accent scale — gray baseline + two vivid outlier colors for Southern Asia Generosity |
| Task 6 | Rainbow (`jet`) killed → grayscale proof → fixed with `viridis` |
| Reflection | 4-question reflection on color scale integrity and policymaker risk |

## Key Principles Applied
- Sequential colormaps for ordered, single-direction data
- Diverging colormaps centered at a meaningful zero midpoint
- Accent scales to highlight story without distorting the whole
- Perceptually uniform colormaps (`viridis`) over rainbow (`jet`)

## Files
- `ppt6_exercise.ipynb` — Completed activity notebook
- `ppt6_demo.ipynb` — Lecture demo notebook
- `ppt6_2015.csv` — World Happiness Report 2015 dataset
