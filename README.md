# Power Shift
## The Geography of South Africa's Energy Transition

## Central research question
How is South Africa's electricity mix changing, where is renewable energy development occurring, and how does that geography intersect with the country's coal-dependent economy?

## Project overview
This repository contains a minimum viable data-analysis project combining national electricity trends with project-level infrastructure and coal-mine workforce geography. The analysis is descriptive and exploratory.

It focuses on three dimensions:
1. Electricity generation trends (coal versus renewables).
2. The geography of coal and renewable infrastructure.
3. The concentration of coal-mine workforce estimates and regional transition context.

## Principal findings
- Coal still dominates electricity generation, but renewable generation has expanded since the 2010s.
- Utility-scale renewable projects are concentrated in provinces such as Northern Cape, Eastern Cape, and Western Cape.
- Reported coal-mine workforce estimates are concentrated in Mpumalanga and nearby provinces, but the data cover only a subset of mines.
- Capacity estimates use original coal units and renewable project phases, not aggregated plant/project records.

## Technology stack
- Python
- Pandas
- GeoPandas
- Matplotlib
- Plotly
- Jupyter notebooks
- Quarto

## Repository structure
```text
power-shift-south-africa/
├── README.md
├── requirements.txt
├── _quarto.yml
├── index.qmd
├── notebooks/
│   ├── 01_data_pipeline.ipynb
│   └── 02_analysis.ipynb
├── data/
│   ├── raw/
│   └── processed/
├── outputs/
│   ├── figures/
│   └── maps/
└── docs/
```

## Data sources
- CSIR media release (context): https://www.csir.co.za/media-hub/media-room
- Stats SA electricity publication (context PDF): https://www.statssa.gov.za/publications/Report-41-01-02/Report-41-01-022024.pdf
- IPP Office and DEE REIPPP pages (context): https://www.ipp-projects.co.za/ and https://www.dee.gov.za/reippp-programme/
- Global Energy Monitor (project-level datasets used for renewable and coal assets, plus coal-mine workforce fields)
- Our World in Data energy dataset (country-level generation series): https://raw.githubusercontent.com/owid/energy-data/master/owid-energy-data.csv
- GeoBoundaries ADM1 for South African provinces: https://www.geoboundaries.org/
- CSIR Eskom Power Stations ArcGIS layer: https://pta-gis-2-web1.csir.co.za/server2/rest/services/Hosted/Eskom_Power_Stations/FeatureServer/0
- DPME Energy ArcGIS service (reference): https://dpmegis.dpme.gov.za/arcgis/rest/services/Energy/MapServer/layers
- GEM data: Creative Commons Attribution 4.0 International. Source-specific release pages and filenames are recorded in `data/processed/source_catalog.csv`.

## Limitations
- Official South African project-level REIPPP datasets were not available as straightforward machine-readable downloads in this implementation pass.
- Coal employment is represented using reported mine-level workforce estimates from GEM coal mine records, not official payroll microdata or a complete provincial employment count.
- Coal-mine workforce coverage is quantified in `data/processed/coal_mines_workforce_coverage.csv`.
- Generation and installed capacity are separate measures and should not be interpreted as equivalent.
- Historical capacity ends in 2025; 2026 is not treated as a complete observation.
- Missing commissioning, retirement, or workforce dates are documented in the pipeline; cancelled, announced, construction, shelved, permitted, and ambiguous coal statuses are excluded from historical operating capacity.
- Generation trends describe observed changes, not direct coal-to-renewable substitution.
- This project does not model future employment displacement or causality.

## Reproducibility
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
2. Run notebooks in order:
   - `notebooks/01_data_pipeline.ipynb`
   - `notebooks/02_analysis.ipynb`
3. Render Quarto page:
   ```bash
   quarto render index.qmd
   ```
4. Open output:
   - `docs/index.html`

## License
Original written content, documentation, and visualizations are licensed under [CC BY 4.0](LICENSE.md). Source code is licensed separately under the [MIT License](LICENSE-CODE.md).

Third-party data and materials remain under their respective licenses and terms.

## Author

Bryan Johns, December 2026  
[bryan.johns@informedwanderer.com](mailto:bryan.johns@informedwanderer.com) | [LinkedIn](https://www.linkedin.com/in/b-johns/) | [GitHub](https://github.com/johbry17) | [Portfolio](https://informedwanderer.com)  
— Fluent in Data. Fluent in Human.