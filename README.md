# Power Shift
## The Geography of South Africa's Energy Transition

**[→ Read the published report](https://johbry17.github.io/Power-Shift/)**

---

South Africa's electricity system is shifting. Coal generation is declining; utility-scale solar and wind are rising. But the new energy economy is not emerging where the old one was built.

This project examines how the geography of South Africa's renewable energy buildout relates to its coal-dependent provinces — asking whether the transition is happening in the same places as the coal economy it is replacing.

---

## Key findings

- **Coal still dominates.** Coal generation fell from ~229 TWh (2016) to ~197 TWh (2025) but remains by far the largest source. Installed coal capacity grew over the same period as Medupi and Kusile units were commissioned, reaching ~45,000 MW by 2025.
- **Renewables are growing fast.** Solar capacity rose from zero to ~5,400 MW and wind to ~4,300 MW by 2025, now totalling ~9,650 MW of operational capacity.
- **The renewable buildout is in the Cape provinces.** The Northern Cape hosts 4,890 MW of combined solar and wind. The Eastern Cape (1,615 MW) and Western Cape (1,296 MW) follow, almost entirely from wind.
- **Mpumalanga is a geographic outlier.** It holds 71% of South Africa's operating coal generating capacity (~32,065 MW) and ~82% of reported coal mine-level workforce (~44,894 workers across 71 mines). It has 51 MW of operational solar and no operational wind.
- **The transition is real, but geographically mismatched.** The emerging renewable economy and the established coal economy occupy almost entirely different parts of the country.

---

## Research design

**Research question:** How is South Africa's electricity mix changing, where is renewable energy development occurring, and how does that geography intersect with the coal-dependent provincial economy?

**Principal indicators:**
- National electricity generation by source (TWh), 2010–2025
- Estimated installed capacity by technology (MW), reconstructed from unit-level records
- Operational renewable capacity by province (solar and wind, MW)
- Operating coal generating capacity by province (MW)
- Reported coal mine-level workforce by province

**Analytical approach:** Descriptive and geographic. No causal inference. Provincial comparisons derived from point-in-polygon spatial joins of project-level records against provincial boundaries.

---

## Principal data sources

| Dataset | Provider | Licence |
|---|---|---|
| Electricity generation (annual, TWh) | [Our World in Data energy dataset](https://raw.githubusercontent.com/owid/energy-data/master/owid-energy-data.csv) | CC BY 4.0 |
| Global Solar Power Tracker (Feb 2026) | [Global Energy Monitor](https://globalenergymonitor.org/projects/global-solar-power-tracker) | CC BY 4.0 |
| Global Wind Power Tracker (Feb 2026) | [Global Energy Monitor](https://globalenergymonitor.org/projects/global-wind-power-tracker) | CC BY 4.0 |
| Global Coal Plant Tracker (Jul 2026) | [Global Energy Monitor](https://globalenergymonitor.org/projects/global-coal-plant-tracker) | CC BY 4.0 |
| Global Coal Mine Tracker (Aug 2026) | [Global Energy Monitor](https://globalenergymonitor.org/projects/global-coal-mine-tracker) | CC BY 4.0 |
| Provincial boundaries (ADM1) | [GeoBoundaries](https://www.geoboundaries.org/api/current/gbOpen/ZAF/ADM1/) | Open Data Commons Attribution |

---

## Selected figures

### The national transition

<picture>
  <source srcset="outputs/figures/01_generation_coal_vs_renewables_dark.png" media="(prefers-color-scheme: dark)">
  <img src="outputs/figures/01_generation_coal_vs_renewables_light.png" alt="Coal generation declining from ~229 to ~197 TWh, aggregate renewables rising from 8 to 33 TWh, 2010–2025">
</picture>

<picture>
  <source srcset="outputs/figures/03_installed_capacity_dark.png" media="(prefers-color-scheme: dark)">
  <img src="outputs/figures/03_installed_capacity_light.png" alt="Installed capacity: coal rising from 36,635 to 45,024 MW, solar to 5,384 MW, wind to 4,263 MW by 2025">
</picture>

### The provincial mismatch

<picture>
  <source srcset="outputs/figures/06_provincial_map_dark.png" media="(prefers-color-scheme: dark)">
  <img src="outputs/figures/06_provincial_map_light.png" alt="Four-panel provincial choropleth showing coal capacity, solar, wind, and mine workforce distributions across South Africa">
</picture>

<picture>
  <source srcset="outputs/figures/07_provincial_scatterplot_dark.png" media="(prefers-color-scheme: dark)">
  <img src="outputs/figures/07_provincial_scatterplot_light.png" alt="Bubble scatter plot: coal capacity vs renewable capacity by province, bubble = mine workforce. Mpumalanga extreme outlier.">
</picture>

<picture>
  <source srcset="outputs/figures/08_mpumalanga_contrast_dark.png" media="(prefers-color-scheme: dark)">
  <img src="outputs/figures/08_mpumalanga_contrast_light.png" alt="Grouped bar chart comparing Mpumalanga and all other provinces on coal capacity, solar, wind, and mine workforce">
</picture>

---

## Technology stack

Python · Pandas · GeoPandas · Matplotlib · Plotly · Jupyter · Quarto

---

## Repository structure

```
Power-Shift/
├── _quarto.yml                 # Quarto site configuration (Observatory theme)
├── config.py                   # GEM API key (git-ignored)
├── requirements.txt
├── notebooks/
│   ├── 01_data_pipeline.ipynb  # Data acquisition, cleaning, spatial joins, provincial analysis
│   └── 02_analysis.ipynb       # Visualizations, provincial analysis, interactive map
├── data/
│   ├── raw/                    # Source files (git-ignored except .gitkeep)
│   └── processed/              # Clean CSVs, GeoJSONs, provincial analysis dataset
├── reports/
│   ├── index.qmd               # Quarto source for the published report
│   ├── maps/                   # Interactive Plotly HTML map
│   ├── scripts/                # site.js (copyright year, smooth scroll)
│   └── themes/                 # Observatory light/dark SCSS themes
├── outputs/
│   └── figures/                # Publication-quality figures (light and dark variants)
└── docs/                       # GitHub Pages output (Quarto render target)
```

---

## Reproducibility

**Requirements:** Python 3.10+, dependencies in `requirements.txt`.

```bash
pip install -r requirements.txt
```

**Step 1 — Data pipeline** (downloads and processes source data):
```bash
jupyter nbconvert --to notebook --execute notebooks/01_data_pipeline.ipynb
```

> GEM tracker files require a presigned URL from GEM's API. The `config.py` file must contain a valid `publishable_key`. If GEM's service is unavailable, download tracker XLSX files manually from the GEM website and place them in `data/raw/`.

**Step 2 — Analysis** (generates figures and interactive map):
```bash
jupyter nbconvert --to notebook --execute notebooks/02_analysis.ipynb
```

**Step 3 — Render publication:**
```bash
quarto render
```

**Step 4 — View output:**
Open `docs/index.html` or the deployed report at [johbry17.github.io/Power-Shift](https://johbry17.github.io/Power-Shift/).

---

## Data quality and limitations

- **Coal employment** is represented by reported mine-level workforce estimates from the GEM Coal Mine Tracker, not official payroll microdata. 89 of 140 non-closed South African mines (63.6%) have reported workforce values.
- **Historical installed capacity** is reconstructed from commissioning and retirement years in GEM unit records. Units with unknown start years are excluded. Coal capacity grew during the study period as Medupi and Kusile came online.
- **Province assignments** use point-in-polygon spatial joins; source-reported province names are used as fallback for unmatched records.
- **Official REIPPP project-level data** were not available as a machine-readable download; GEM tracker records are used as the principal renewable project source.
- This analysis is descriptive. It does not model employment displacement, estimate transition costs, or establish causal relationships.

---

## License

Original written content, documentation, and visualizations: [CC BY 4.0](LICENSE.md).  
Source code: [MIT License](LICENSE-CODE.md).  
Third-party data remains under its respective licence (see `data/processed/source_catalog.csv`).

---

## Author

Bryan Johns, December 2026  
[bryan.johns@informedwanderer.com](mailto:bryan.johns@informedwanderer.com) · [LinkedIn](https://www.linkedin.com/in/b-johns/) · [GitHub](https://github.com/johbry17) · [Portfolio](https://informedwanderer.com)  
— Fluent in Data. Fluent in Human.