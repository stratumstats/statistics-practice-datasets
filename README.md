# Stratum sample datasets for statistics practice

Seven clean, documented CSV files for teaching and learning statistics and data visualization. Every column is described below. All data is **synthetic** (no real people or companies) and released into the public domain under **CC0 1.0**: use it in courses, textbooks, tutorials, blog posts and screenshots, with no attribution required.

- Home page, with a page per dataset: https://stratumstats.com/datasets/
- A free 25-lesson tutorial that uses these files: https://stratumstats.com/tutorial/
- Format: CSV, UTF-8, comma-delimited, one header row. Dates are ISO 8601 (`YYYY-MM-DD`).

| File | Rows | Columns | Best for |
|---|---|---|---|
| [`data/housing_market.csv`](data/housing_market.csv) | 1,500 listings | 15 (8 numeric, 6 categorical, 1 date) | Histograms · correlation · linear regression · grouping |
| [`data/retail_sales.csv`](data/retail_sales.csv) | 18,818 orders | 9 (5 numeric, 3 categorical, 1 date) | Time series · grouping · joins · aggregation |
| [`data/stores.csv`](data/stores.csv) | 20 stores | 7 (2 numeric, 4 categorical/ID, 1 year) | Joins / merge keys · lookup dimension |
| [`data/clinical_trial.csv`](data/clinical_trial.csv) | 220 patients | 10 (5 numeric, 4 categorical, 1 ID) | Two-sample t-test · effect size · paired pre/post |
| [`data/survey_responses.csv`](data/survey_responses.csv) | 1,600 respondents | 10 (3 numeric, 6 categorical, 1 ID) | Categorical charts · contingency tables · cross-tabs |
| [`data/region_satisfaction.csv`](data/region_satisfaction.csv) | 8 regions | 4 (3 numeric, 1 categorical) | Dumbbell charts · dot plots · before/after gaps |
| [`data/process_measurements.csv`](data/process_measurements.csv) | 2,000 measurements | 13 (6 numeric, 6 categorical, 1 timestamp) | Control charts (SPC) · normality · Pareto |

## Housing market dataset

`data/housing_market.csv` · 1,500 listings · ~136 KB · documented at https://stratumstats.com/datasets/housing-market/

Fifteen hundred residential listings with prices, size, condition, and dates — a mixed numeric-and-categorical dataset that's ideal for histograms, correlation, and your first regression.

| Column | Type | Description |
|---|---|---|
| `ListingID` | ID | Unique listing identifier (e.g. L00001). |
| `City` | Categorical | City the property is in. |
| `Neighborhood` | Categorical | Neighborhood within the city. |
| `PropertyType` | Categorical | Condo, Townhouse, Single Family, or Multi-Family. |
| `Condition` | Categorical | Reported condition (Poor → Excellent). |
| `Bedrooms` | Integer | Number of bedrooms. |
| `Bathrooms` | Numeric | Bathrooms, in halves (e.g. 2.5). |
| `SqFt` | Integer | Interior floor area, square feet. |
| `LotSize_sqft` | Integer | Lot size in square feet (0 for condos). |
| `Age_years` | Integer | Age of the property in years. |
| `GarageSpaces` | Integer | Number of garage spaces. |
| `ListPrice` | Integer | Asking price in dollars. |
| `PricePerSqFt` | Numeric | List price divided by interior area. |
| `DaysOnMarket` | Integer | Days the listing has been active. |
| `ListingDate` | Date | Date listed (YYYY-MM-DD). |

**Things to try**

- **See the price distribution.** A histogram of `ListPrice` shows a classic right skew — perfect for talking about [mean vs median](https://stratumstats.com/glossary/mean-median-mode/). - [Histograms lesson](https://stratumstats.com/tutorial/05-histograms/)
- **Correlate the numerics.** How tightly do `SqFt`, `Bedrooms`, and `ListPrice` move together? - [Correlation lesson](https://stratumstats.com/tutorial/12-correlation-analysis/) · [What is r?](https://stratumstats.com/glossary/correlation-coefficient/)
- **Build a regression.** Predict `ListPrice` from size, age, and condition, then read the [R²](https://stratumstats.com/glossary/r-squared/). - [Regression lesson](https://stratumstats.com/tutorial/17-linear-regression/)
- **Compare groups.** Box plots of price by `PropertyType` reveal how condos, townhouses, single-family and multi-family homes differ. - [Box & violin lesson](https://stratumstats.com/tutorial/06-box-violin-plots/)

## Retail sales dataset

`data/retail_sales.csv` · 18,818 orders · ~1.1 MB · documented at https://stratumstats.com/datasets/retail-sales/

Two years of retail orders you can group, total, and join to a store lookup table — for time-series and reshaping practice.

| Column | Type | Description |
|---|---|---|
| `OrderID` | ID | Unique order id (e.g. O002551). |
| `StoreID` | Categorical | Store key — joins to the Stores table. |
| `Date` | Date | Order date (YYYY-MM-DD). |
| `ProductCategory` | Categorical | e.g. Electronics, Apparel. |
| `Channel` | Categorical | In-Store or Online. |
| `Units` | Integer | Units sold in the order. |
| `UnitPrice` | Numeric | Price per unit, dollars. |
| `Discount` | Numeric | Fractional discount (0–1). |
| `Revenue` | Numeric | Net revenue for the order, dollars. |

**Things to try**

- **Plot revenue over time.** A trend chart of `Revenue` by month traces 24 months of seasonal pattern. - [Trend & time series lesson](https://stratumstats.com/tutorial/18-trend-time-series/)
- **Join to the store table.** Merge on `StoreID` to enrich each order with its region and type. - [Reshaping data lesson](https://stratumstats.com/tutorial/04-reshaping-data/) · [Stores dataset](https://stratumstats.com/datasets/stores/)
- **Aggregate by category and channel.** A bar chart of revenue grouped by `ProductCategory` or `Channel` shows where the money comes from. - [Pie, bar & mosaic lesson](https://stratumstats.com/tutorial/10-pie-bar-mosaic/)

## Stores dataset

`data/stores.csv` · 20 stores · ~1 KB · documented at https://stratumstats.com/datasets/stores/

A small store dimension table — the lookup side of a key-based join with the Retail Sales orders.

| Column | Type | Description |
|---|---|---|
| `StoreID` | ID | Store key — joins to Retail Sales. |
| `StoreName` | Categorical | Display name. |
| `Region` | Categorical | Northeast/Midwest/South/West. |
| `City` | Categorical | City. |
| `StoreType` | Categorical | Outlet, Standard, or Flagship. |
| `SqFt` | Integer | Store floor area. |
| `OpenedYear` | Integer | Year the store opened. |

**Things to try**

- **Use it as a lookup table.** Run a Merge/join with [Retail Sales](https://stratumstats.com/datasets/retail-sales/) on `StoreID`. - [Reshaping data lesson](https://stratumstats.com/tutorial/04-reshaping-data/)
- **Enrich, then group.** Add `Region` and `StoreType` to each order, then group your sales by them.

## Clinical trial dataset

`data/clinical_trial.csv` · 220 patients · ~11 KB · documented at https://stratumstats.com/datasets/clinical-trial/

A two-arm trial with baseline and 12-week scores — purpose-built for two-sample comparisons and effect sizes.

| Column | Type | Description |
|---|---|---|
| `PatientID` | ID | Unique patient identifier (e.g. P182). |
| `Group` | Categorical | Treatment or Control arm. |
| `Sex` | Categorical | Patient sex (F/M). |
| `AgeYears` | Integer | Age in years. |
| `Site` | Categorical | Trial site (Site-1…). |
| `BaselineScore` | Numeric | Score at enrollment. |
| `Week12Score` | Numeric | Score at 12 weeks. |
| `ChangeFromBaseline` | Numeric | Week12 − Baseline. |
| `Biomarker_ng_mL` | Numeric | Biomarker concentration, ng/mL. |
| `Responder` | Categorical | Yes/No clinical responder. |

**Things to try**

- **Compare the two arms.** Test `ChangeFromBaseline` for Treatment vs Control with a two-sample test. - [Two-sample comparison lesson](https://stratumstats.com/tutorial/14-two-sample-comparison/)
- **Read the result.** Interpret the [p-value](https://stratumstats.com/glossary/p-value/) and the [effect size](https://stratumstats.com/glossary/effect-size/) — or use the [effect size calculator](https://stratumstats.com/calculators/effect-size/).
- **Cross-tabulate.** Build a contingency table of `Group` × `Responder` to see who responded.
- **Check normality.** Use a Q-Q plot to see whether the scores are roughly normal. - [Q-Q plots & normality lesson](https://stratumstats.com/tutorial/08-qq-plots-normality/)

## Survey responses dataset

`data/survey_responses.csv` · 1,600 respondents · ~90 KB · documented at https://stratumstats.com/datasets/survey-responses/

Customer-survey responses with plans, regions, and satisfaction ratings — for pie/bar/mosaic charts and contingency analysis.

| Column | Type | Description |
|---|---|---|
| `RespondentID` | ID | Unique respondent identifier (e.g. R0001). |
| `Region` | Categorical | Region (Northeast/Midwest/South/West). |
| `AgeGroup` | Categorical | Age band like 18-24, 25-34. |
| `Gender` | Categorical | Female/Male/Nonbinary. |
| `Plan` | Categorical | Basic, Pro, or Enterprise. |
| `Tenure_months` | Integer | Months as a customer. |
| `Satisfaction` | Categorical (ordinal) | Very Unsatisfied → Very Satisfied. |
| `WouldRecommend` | Categorical | Yes/No. |
| `PrimaryChannel` | Categorical | Device/channel, e.g. Android/iOS/Web. |
| `SupportTickets` | Integer | Number of tickets filed. |

**Things to try**

- **Chart a category.** Show `Plan` or `Satisfaction` with a pie, bar, or mosaic chart. - [Pie, bar & mosaic lesson](https://stratumstats.com/tutorial/10-pie-bar-mosaic/)
- **Cross-tab and test.** Cross-tab `Plan` × `Satisfaction` and run a chi-square test of independence. - [Contingency & differences lesson](https://stratumstats.com/tutorial/16-manova-contingency-differences/)
- **Mind the order.** Note that `Satisfaction` is an ordinal category — its levels run from Very Unsatisfied to Very Satisfied.
- **Relate two categories.** See how `WouldRecommend` relates to `Satisfaction`.

## Region satisfaction dataset

`data/region_satisfaction.csv` · 8 regions · <1 KB · documented at https://stratumstats.com/datasets/region-satisfaction/

Eight sales regions, each with a 2024 and a 2025 satisfaction score — a wide, two-endpoint table built for dumbbell charts, dot plots, and before/after comparisons.

| Column | Type | Description |
|---|---|---|
| `Region` | Categorical | One of eight US sales regions (Pacific Northwest, West, Southwest, Mountain, Midwest, Southeast, Mid-Atlantic, Northeast). The category label / centerline of a dumbbell. |
| `Satisfaction_2024` | Number | Mean customer-satisfaction score for 2024, on a 0–100 scale. The first endpoint. |
| `Satisfaction_2025` | Number | Mean satisfaction score for 2025, same 0–100 scale. The second endpoint — the gap to 2024 is the story. |
| `Responses` | Integer | How many respondents stand behind each region's score. |

**Things to try**

- **Draw a dumbbell.** Use `Region` as the row label and `Satisfaction_2024` + `Satisfaction_2025` as the two endpoints. The length and direction of each connector is the year-over-year change. - [Comparison charts lesson](https://stratumstats.com/tutorial/10-pie-bar-mosaic/)
- **Rank with a dot plot.** Plot `Satisfaction_2025` by `Region` as a dot plot to rank the regions with far less ink than a bar chart.
- **Spot the reversals.** Most regions rose from 2024 to 2025, but a couple slipped. Which connectors point the "wrong" way?
- **Weight by confidence.** `Responses` tells you how much data backs each score.

## Process measurements dataset

`data/process_measurements.csv` · 2,000 measurements · ~155 KB · documented at https://stratumstats.com/datasets/process-measurements/

A time-ordered manufacturing log with deliberate drift and defect counts — the dataset behind the control-chart, normality, and Pareto lessons.

| Column | Type | Description |
|---|---|---|
| `Timestamp` | DateTime | Measurement time, YYYY-MM-DD HH:MM, in time order. |
| `Lot` | Categorical | Production lot id (e.g. L0001). |
| `Wafer` | Integer | Wafer number within the lot. |
| `Tool` | Categorical | Processing tool (Tool-A/Tool-B…). |
| `Recipe` | Categorical | Process recipe (Fast/Standard/Fine). |
| `Shift` | Categorical | Day/Swing/Night. |
| `Thickness_nm` | Numeric | Film thickness in nanometers. Differs by tool and recipe. |
| `Conductivity` | Numeric | Measured conductivity. Drifts upward over the run, with a step shift late on. |
| `Resistivity` | Numeric | Measured resistivity. |
| `UnitsInspected` | Integer | Units inspected in the sample. |
| `Fails` | Integer | Number failing inspection. |
| `ParticleCount` | Integer | Particle defects counted. |
| `Disposition` | Categorical | Pass/Rework/Scrap. |

**Things to try**

- **Catch the drift.** Plot `Conductivity` on an I-MR or X-bar control chart, with automatic Nelson-rule flags. - [Shewhart control charts lesson](https://stratumstats.com/tutorial/19-control-charts-shewhart/)
- **Compare recipes.** Run a one-way ANOVA of `Thickness_nm` by `Recipe`, then add `Tool` as a second factor. - [ANOVA lesson](https://stratumstats.com/tutorial/15-anova/)
- - **Chart the fail rate.** Put `Fails` over `UnitsInspected` on a p-chart. - [Attribute control charts lesson](https://stratumstats.com/tutorial/20-control-charts-attributes/)
- **Check for normality.** See whether `Thickness_nm` is normal with a Q-Q plot. - [Q-Q plots lesson](https://stratumstats.com/tutorial/08-qq-plots-normality/) · [Normal distribution](https://stratumstats.com/glossary/normal-distribution/)
- **Rank the defect causes.** A Pareto chart sorts the biggest contributors first. - [Dot-strip & Pareto lesson](https://stratumstats.com/tutorial/09-dotstrip-pareto/) · relate spread to [standard deviation](https://stratumstats.com/glossary/standard-deviation/)

## How the data was made

Each file is generated by a seeded script so that it shows a specific, teachable feature: a right-skewed price distribution, a process that drifts out of control, a treatment effect of known size, and so on. Because the data is synthetic, it is safe to redistribute and to use in screenshots.

## License

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). No rights reserved. A link back to https://stratumstats.com/datasets/ is appreciated but not required.

## Suggested citation

Stratum (2026). *Stratum sample datasets for statistics practice* [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25021106
