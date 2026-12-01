# grat

The Groundwater Recharge Assessment Tool (GRAT) is a geospatial decision-support 
tool to help water managers assess groundwater recharge potential and implement 
recharge initiatives that achieve local goals. 

Co-developed by Sustainable Conservation and Earth Genome, and built by Blue Raster,
GRAT allows users to run custom scenarios over a specified time period (e.g., 50 years) 
to evaluate where, when, and how much water can be recharged based on best available 
data and hydrologic, agronomic, and geologic science. It models how water available for
recharge is allocated, day by day across a span of water years, to canals, basins and
farm fields, and reports the resulting groundwater recharge.

## Installation

```bash
pip install grat
```

## Quick start

```python
from grat import read_report, run_grat

result = run_grat(
    sites, wafr, bottlenecks, crop_calendar, precip, reports=["annual_summary_recharge", "acres_available_and_used"]
)

result["zip_path"]  # the results archive
result["reports"]  # the report names that were produced

df = read_report(result["output_folder"], "annual_summary_recharge")
```

`sites` should already be sorted into processing order with
`grat.model.sorters.sort_sites`. `run_grat` runs every water year in `wafr` unless you
pass `years`. The
[Oak Valley walkthrough](https://github.com/blueraster/earth-genome-grat/blob/main/examples/oak_valley_walkthrough.ipynb)
notebook loads the sample data and shows every step.

## Where to go next

- [Data preparation guide](dataprep.md) - This guide shows a user how to prepare the
  data inputs for GRAT.
- [Model guide](model.md) — This guide highlights key concepts, including sites, 
  allocation order, bottlenecks, transfers, and running the year loop yourself.
- [Reports guide](reports.md) — This guide contains the report catalog, what each
  report contains, and how to read one back.
- **API reference** (left-hand menu) — The contents of this menu document the Python code,
  and are generated from the docstrings in `src/grat` on every push to `main`.
