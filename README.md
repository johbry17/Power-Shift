# Power Shift

*The Geography of South Africa's Energy Transition*

South Africa's electricity system is changing. Coal generation is declining, while utility-scale solar and wind are expanding. But the emerging renewable economy is not taking shape where the country's established coal economy is concentrated.

This project examines the changing electricity mix and maps the geography of renewable energy development against South Africa's coal-fired power infrastructure and coal-dependent provincial economies.

🔗 [Read the published report](https://johbry17.github.io/Power-Shift/)

---

## Contents

- [Key Findings](#key-findings)
- [Research Design](#research-design)
- [Selected Figures](#selected-figures)
  - [The National Transition](#the-national-transition)
  - [The Provincial Geography](#the-provincial-geography)
  - [Mpumalanga: The Geographic Mismatch](#mpumalanga-the-geographic-mismatch)
- [Data Sources](#data-sources)
- [Technology Stack](#technology-stack)
- [Repository Structure](#repository-structure)
- [Reproducibility](#reproducibility)
- [Data Quality and Limitations](#data-quality-and-limitations)
- [License](#license)
- [Author](#author)

---

## Key Findings

- **Coal remains dominant.** Annual coal generation declined from approximately 229 TWh in 2016 to 197 TWh in 2025. Installed coal capacity, however, increased to approximately 45,000 MW as Medupi and Kusile units were commissioned.

- **Renewables are expanding rapidly.** By 2025, operational solar capacity reached approximately 5,384 MW and wind reached 4,263 MW, together representing nearly 9,650 MW of installed capacity.

- **Renewable development is concentrated in the Cape provinces.** The Northern Cape leads with 4,890 MW of combined solar and wind capacity, followed by the Eastern Cape (1,615 MW) and Western Cape (1,296 MW).

- **Mpumalanga remains the center of the coal economy.** The province holds approximately 71% of South Africa's operating coal generating capacity (32,065 MW) and 82% of reported mine-level workforce (44,894 workers across 71 mines). It has just 51 MW of operational solar and no operational wind.

- **The transition is geographically uneven.** The emerging renewable energy economy and the established coal economy occupy substantially different parts of the country, raising questions about the regional distribution of transition opportunities and risks.

## Research Design

**Research question:** How is South Africa's electricity mix changing, where is renewable energy development occurring, and how does that geography intersect with the coal-dependent provincial economy?

**Principal indicators:**

- National electricity generation by source (TWh), 2010–2025
- Estimated installed generating capacity by technology (MW)
- Operational renewable capacity by province (solar and wind, MW)
- Operating coal generating capacity by province (MW)
- Reported coal mine-level workforce by province

**Analytical approach:** Descriptive and geographic. Project- and facility-level records are assigned to provincial boundaries using point-in-polygon spatial joins. Provincial comparisons examine the distribution of coal infrastructure, renewable capacity, and reported mining employment.

The analysis does not attempt causal inference.

---

## Selected Figures

### The National Transition

![Coal generation and renewable generation, 2016–2025. Light theme.](outputs/figures/01_generation_coal_vs_renewables_light.png#gh-light-mode-only)
![Coal generation and renewable generation, 2016–2025. Dark theme.](outputs/figures/01_generation_coal_vs_renewables_dark.png#gh-dark-mode-only)

*Figure 1. Annual electricity generation from coal and aggregate renewables. Coal output has declined while renewable generation has expanded, although coal remains the dominant source.*

![Electricity generation by source, 2010–2025. Light theme.](outputs/figures/02_generation_by_source_light.png#gh-light-mode-only)
![Electricity generation by source, 2010–2025. Dark theme.](outputs/figures/02_generation_by_source_dark.png#gh-dark-mode-only)

*Figure 2. South Africa's electricity generation mix. Solar and wind become increasingly visible in the national energy profile from the mid-2010s onward.*

![Estimated installed generating capacity by technology, 2010–2025. Light theme.](outputs/figures/03_installed_capacity_light.png#gh-light-mode-only)
![Estimated installed generating capacity by technology, 2010–2025. Dark theme.](outputs/figures/03_installed_capacity_dark.png#gh-dark-mode-only)

*Figure 3. Reconstructed installed capacity by technology. Coal capacity continued to grow as new power station units were commissioned, even as renewable capacity expanded.*

### The Provincial Geography

![Operational renewable generating capacity by province. Light theme.](outputs/figures/04_renewables_by_province_light.png#gh-light-mode-only)
![Operational renewable generating capacity by province. Dark theme.](outputs/figures/04_renewables_by_province_dark.png#gh-dark-mode-only)

*Figure 4. Provincial distribution of operational solar and wind capacity. The Northern Cape leads in combined renewable capacity, with the Eastern and Western Cape following.*

![Reported coal mine workforce by province. Light theme.](outputs/figures/05_coal_workforce_by_province_light.png#gh-light-mode-only)
![Reported coal mine workforce by province. Dark theme.](outputs/figures/05_coal_workforce_by_province_dark.png#gh-dark-mode-only)

*Figure 5. Reported mine-level workforce estimates by province. Mpumalanga accounts for approximately 82% of the workforce reported in the tracker.*

![Provincial distributions of coal capacity, solar, wind, and coal mine workforce. Light theme.](outputs/figures/06_provincial_map_light.png#gh-light-mode-only)
![Provincial distributions of coal capacity, solar, wind, and coal mine workforce. Dark theme.](outputs/figures/06_provincial_map_dark.png#gh-dark-mode-only)

*Figure 6. Four-panel provincial comparison of coal generating capacity, solar capacity, wind capacity, and reported coal mine workforce. The maps reveal the contrasting geography of the established and emerging energy economies.*

### Mpumalanga: The Geographic Mismatch

![Coal generating capacity versus renewable capacity by province, with bubble size representing reported mine workforce. Light theme.](outputs/figures/07_provincial_scatterplot_light.png#gh-light-mode-only)
![Coal generating capacity versus renewable capacity by province, with bubble size representing reported mine workforce. Dark theme.](outputs/figures/07_provincial_scatterplot_dark.png#gh-dark-mode-only)

*Figure 7. Provincial coal dependence versus renewable capacity. Mpumalanga stands apart with substantial coal infrastructure, minimal renewable capacity, and the country's largest reported mine workforce.*

![Mpumalanga compared with the rest of South Africa across coal capacity, solar, wind, and mine workforce. Light theme.](outputs/figures/08_mpumalanga_contrast_light.png#gh-light-mode-only)
![Mpumalanga compared with the rest of South Africa across coal capacity, solar, wind, and mine workforce. Dark theme.](outputs/figures/08_mpumalanga_contrast_dark.png#gh-dark-mode-only)

*Figure 8. Mpumalanga's concentration of coal infrastructure and mining employment contrasted with its limited operational renewable capacity.*

---

## Data Sources

| Dataset | Provider | Licence |
|---|---|---|
| Electricity generation, 2010–2025 | [Our World in Data](https://github.com/owid/energy-data) | CC BY 4.0 |
| Global Solar Power Tracker (Feb 2026) | [Global Energy Monitor](https://globalenergymonitor.org/projects/global-solar-power-tracker) | CC BY 4.0 |
| Global Wind Power Tracker (Feb 2026) | [Global Energy Monitor](https://globalenergymonitor.org/projects/global-wind-power-tracker) | CC BY 4.0 |
| Global Coal Plant Tracker (Jul 2026) | [Global Energy Monitor](https://globalenergymonitor.org/projects/global-coal-plant-tracker) | CC BY 4.0 |
| Global Coal Mine Tracker (Aug 2026) | [Global Energy Monitor](https://globalenergymonitor.org/projects/global-coal-mine-tracker) | CC BY 4.0 |
| Provincial boundaries (ADM1) | [GeoBoundaries](https://www.geoboundaries.org/api/current/gbOpen/ZAF/ADM1/) | ODC Attribution |

The Our World in Data energy dataset provides the national generation series. Global Energy Monitor supplies the principal project- and facility-level infrastructure records. GeoBoundaries provides the provincial geography used for spatial analysis.

## Technology Stack

Python · Pandas · GeoPandas · Matplotlib · Plotly · Jupyter · Quarto

## Repository Structure

```text
Power-Shift/
├── _quarto.yml
├── config.py
├── requirements.txt
├── notebooks/
│   ├── 01_data_pipeline.ipynb
│   └── 02_analysis.ipynb
├── data/
│   ├── raw/
│   └── processed/
├── reports/
│   ├── index.qmd
│   ├── maps/
│   ├── scripts/
│   └── themes/
├── outputs/
│   └── figures/
└── docs/
```

## Reproducibility

**Requirements:** Python 3.10+, with dependencies listed in `requirements.txt`.

Install dependencies:

```bash
pip install -r requirements.txt
```

**1. Run the data pipeline**

Downloads and processes the source datasets:

```bash
jupyter nbconvert --to notebook --execute notebooks/01_data_pipeline.ipynb
```

GEM tracker files require a presigned download URL obtained through GEM's API. A valid `publishable_key` must be configured in the git-ignored `config.py`. If the service is unavailable, tracker spreadsheets can be downloaded manually from the GEM website and placed in `data/raw/`.

**2. Run the analysis**

Generates publication figures, provincial comparisons, and the interactive infrastructure map:

```bash
jupyter nbconvert --to notebook --execute notebooks/02_analysis.ipynb
```

**3. Render the report**

```bash
quarto render
```

**4. View the publication**

Open `docs/index.html` or visit the [published report](https://johbry17.github.io/Power-Shift/).

## Data Quality and Limitations

- **Coal employment:** Workforce figures are reported mine-level estimates from GEM, not official payroll microdata. Estimates are available for 89 of 140 non-closed South African mines (63.6%). Provincial workforce shares describe the covered subset.
- **Historical capacity:** Installed capacity is reconstructed from commissioning and retirement years in GEM unit-level records. Units with unknown commissioning years are excluded.
- **Province assignments:** Facility coordinates are assigned using point-in-polygon spatial joins. Source-reported province names provide a fallback for unmatched records.
- **Renewable project coverage:** Official REIPPP project-level records were not available as a machine-readable download. GEM tracker records are used as the principal renewable infrastructure source.
- **Geographic interpretation:** Resource availability, grid infrastructure, and project economics influence renewable siting. Geographic separation does not, by itself, demonstrate a policy failure or quantify employment displacement.
- **Analytical scope:** This is a descriptive analysis. It does not estimate causal employment displacement, quantify transition costs, or model future energy scenarios.

## License

Original written content, documentation, and visualizations: [CC BY 4.0](LICENSE.md).

Source code: [MIT License](LICENSE-CODE.md).

Third-party datasets remain subject to their respective licences. See `data/processed/source_catalog.csv` for dataset-level attribution.

---

## Author

**Bryan Johns** · December 2026  
[bryan.johns@informedwanderer.com](mailto:bryan.johns@informedwanderer.com) · [LinkedIn](https://www.linkedin.com/in/b-johns/) · [GitHub](https://github.com/johbry17) · [Portfolio](https://informedwanderer.com)  
*Fluent in Data. Fluent in Human.*
