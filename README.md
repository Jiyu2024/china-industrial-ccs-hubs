# Planning China's Industrial Carbon Capture and Storage through Regional Hub Networks

Aggregate model results | Version 1 | Jiyu Li, Mingsheng Zhao, Ruming Cao, Sairedaer Maimaiti and Chuan Zhang

## Scope and units

These files support the reported comparisons. They do not contain individual oilfield records, source coordinates, model input databases or solver files. The annual model has 30 operating periods labeled by start year from 2030 to 2059. The horizon closes at the start of 2060. Monetary values are constant 2023 Chinese yuan (CNY). Volumes are metric tonnes of CO2 (t), million tonnes (Mt) or billion tonnes (Gt). Percent changes are relative to the two-tier reference H2 unless specified. Blank or NA values indicate unavailable or inapplicable comparisons, not zero.

## Tables

**[01_annual.csv](01_annual.csv)** — H2 annual flows, costs and counts of new assets. Net cost equals gross cost less modeled enhanced oil recovery (EOR) revenue. Each delta is current year minus previous year. Incremental cost is the ratio of the expenditure change to the change in permanent storage above 1 Mt (Section S9).

**[02_gross_stage_costs.csv](02_gross_stage_costs.csv)** — H2 annual fixed and variable expenditure in CNY, before EOR revenue. For Table S8 subtract each 2034 value from 2035 and divide by 18.5 million t. EOR revenue does not change at the reported precision.

**[03_service_zones.csv](03_service_zones.csv)** — H2 values by main-hub zone, including cumulative storage, net expenditure (billion CNY), cost per tonne permanently stored, flow-weighted distance, industry Herfindahl-Hirschman index and 2050 counts. See Tables 1 and S3-S5.

**[04_architectures.csv](04_architectures.csv)** — full-horizon capture, transport including hubs, net storage and total costs (CNY). H0 direct, H1 main hub, H2 both hub levels, HF flexible. Counts and entry flows refer to 2050. Shares are fractions from 0 to 1.

**[05_scenarios.csv](05_scenarios.csv)** — labels correspond to Table S2. Repricing the fixed network and reoptimizing a network are separate comparisons. All percentage fields use percentage units.

**[06_basin_balance.csv](06_basin_balance.csv)** — cumulative permanent storage by basin in tonnes. Change is S16 minus H2. These are net differences, not traced bilateral transfers.

**[07_HF_routes.csv](07_HF_routes.csv)** — rounded Table S10 results. In 2050 each active source has one positive outbound link. Median capturable supply is unweighted across sources in each group.

**[08_scenario_definitions.csv](08_scenario_definitions.csv)** — Match display_id to table 05. Four values in a cost or price series refer to the first period, 2040, 2050 and the last period. The scenario designs are exogenous assumptions.

## Interpretation and citation

See the manuscript and Supplementary Material for methods, assumptions, source citations and access restrictions. Independent reruns require the original inputs, model and solver. No third-party rights are conveyed by these files.

Scenario unit costs use the H2 net expenditure multiplied by (1 + reoptimized cost change / 100) and divided by scenario stored tonnes. Changes in unit cost use the unrounded H2 unit cost. Very small nonzero changes on the plateau reflect numerical precision.

The H2 reference stores 10.4125 Gt cumulatively. Divide total net expenditure by cumulative stored tonnes for the national average (971 CNY/t, rounded). The incremental cost series uses successive annual differences. Architecture and scenario results compare feasible designs.

See [input sources and access conditions](SOURCES.md). When citing this dataset, include the authors, study title, aggregate model results, version 1 and the permanent link to the release or archived record.
