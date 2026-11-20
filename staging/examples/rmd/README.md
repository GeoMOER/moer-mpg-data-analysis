# Course example sources

Published Markdown in `docs/units/` is the course reference. Use **Example** for demonstrations, **Exercise** for independent student practice, and plain titles for explanations and resources. Steps within a page inherit its role; retain assignment status labels. Match a source by its content before rendering: historical source numbers do not always match published page numbers. Keep existing public URLs and figure paths. Review generated output before incorporating it into a course page.

## Active sources for Unit 03

| Rmd source | Published Markdown under `docs/units/` | Maintenance note |
|---|---|---|
| `unit03-04_csv_io.Rmd` | `_unit03/unit03-04_csv_io.md` | Import and preparation for exploration. |
| `unit03-03_visualization.Rmd` | `_unit03/unit03-05_visualization.md` | Basic plot selection; existing permalink retains the old URL. |
| `unit03-06_exploration.Rmd` | `_unit03/unit03-06_exploration.md` | Core summaries/plots and four-panel layout before Assignment 03. |

Unit 03 contains the basic exploration needed for Assignment 03. Further diagnostic tools are integrated into the Unit-05 regression example; former Unit-03 extension URLs/anchors redirect there outside the active learning path. The historical aggregation source remains unpublished.

## Active sources for Units 04–12

| Rmd source | Published Markdown under `docs/units/` | Maintenance note |
|---|---|---|
| `unit04-02_na.Rmd` | `_unit04/unit04-02_na.md` | Current English lesson. |
| `unit04-04_sorting.Rmd` | `_unit04/unit04-04_sorting.md` | Current complete-row sorting example. |
| `unit04-04a_text.Rmd` | `_unit04/unit04-04a_text.md` | Current text-splitting example. |
| `unit04-04b_reshaping.Rmd` | `_unit04/unit04-04b_reshaping.md` | Base R `reshape()` and `aggregate()`; no extra package. |
| `unit04-06_merging.Rmd` | `_unit04/unit04-04c_merging.md` | Source keeps its older filename. |
| `unit04-05_cleaning.Rmd` | `_unit04/unit04-05_cleaning.md` | Land-use exercise with an expandable worked example. |
| `unit05-02_linear_regression.Rmd` | `_unit05/unit05-03_linear_regression.md` | Portable model-fitting example; continues on the separate assumptions page. |
| `unit05-03a_assumptions.Rmd` | `_unit05/unit05-03a_assumptions.md` | Core residual diagnostics and Assignment-05 transition; recreates the Anscombe fits independently. Both Unit-05 sources use `mpg.unit05.fig.path`. |
| `unit06-02_cross_validation.Rmd` | `_unit06/unit06-02_cross_validation.md` | Current executable source: one held-out prediction, one complete holdout run, a short function, repeated scores, four folds and a 15-minute exercise; portable `mpg.unit06.fig.path`. |
| `unit07-01a_multiple_linear_regression.Rmd` | `_unit07/unit07-01a_multiple_linear_regression.md` | Read the shared CSV, fit one and two predictors, and read the two-predictor model summary. |
| `unit07-02_variable_selection.Rmd` | `_unit07/unit07-02_variable_selection.md` | Compare backward and forward selection with one AIC score table and introduce the scoring measures. |
| `unit07-02a_cross_validation.Rmd` | `_unit07/unit07-02a_cross_validation.md` | Use the same data for fixed-fold RMSE, the exercise and independent evaluation. |
| `unit08-02_generalized_additive_models.Rmd` | `_unit08/unit08-02_generalized_additive_models.md` | Current executable source: basis dimension versus penalty, fit → predict → score before repetition, a 15-minute exercise and separate tuning/final evaluation; portable `mpg.unit08.fig.path`. |
| `unit09-01a_datetime.Rmd` | `_unit09/unit09-01a_datetime.md` | Dates, time zones and calendar components before DWD; moved from Unit 04. The old Unit-04 URL redirects outside the teaching collection. |
| `unit09-02_time_series.Rmd` | `_unit09/unit09-02_time_series.md` | Current portable source: retain the hourly calendar, mark incomplete monthly means NA, and use complete 2010–2018 examples; `mpg.unit09.fig.path`. |
| `unit09-03_arima.Rmd` | `_unit09/unit09-03_arima.md` | Current portable source: one explained seasonal ARIMA fit and chronological 2017–2018 comparison; explicit forecast setup; `mpg.unit09.fig.path`. |
| `unit10-02_time_series_analysis.Rmd` | `_unit10/unit10-02_time_series_analysis.md` | Current portable source: complete 2010–2018 calendar, decomposition, descriptive trend and simple seasonal terms for the NAO assignment; `mpg.unit10.fig.path`. |
| `unit10-03_time_series_clustering.Rmd` | Retired; previous URL redirects outside the teaching collection. | Optional detour removed; dated project archive retains the previous source and figures. |
| `unit11-02_colours.Rmd` | `_unit12/unit12-02_colours.md` | Ready-made base R palettes and practical choice; the legacy `e11-02` image directory is intentional. |
| `unit12-03_colour_maps.Rmd` | `_unit12/unit12-03_colour_maps.md` | Created from the current published lesson on 26.10.2026; no historical map Rmd was found. Uses Natural Earth boundaries and simulated values; class counts are bar charts. |

Units 04–12 introductions, assignments, MOHA links and external-resource pages are maintained directly as Markdown unless listed above. Unit 12's workshop and R Graph Gallery links point to external material; the historical drafts below are not their sources.

## Historical drafts

| Source | Status |
|---|---|
| `unit11-01_plotting_advanced.Rmd` | Mixed crop/disaster draft with unresolved objects; no active published counterpart. |
| `unit11-03_plotting_tics.Rmd` | Matches the unpublished `staging/unit12-04_plotting_tics.md` draft. |
| `unit11-04_wide_long_format.Rmd` | Historical regional-data/lattice example; no active Unit-12 counterpart. The current Unit-04 reshaping source is listed separately. |

Keep these drafts separate from active course sources. Their preservation does not authorize publishing or blindly rendering them over current lessons.

## Figures and accessibility

Published plot images remain at their existing paths. Informative images have descriptions of their variables, panels and relevant patterns. Matching source chunks carry `fig.alt`, including a vector of descriptions where one chunk creates several figures. Nearby prose explains complex comparisons.

The Unit-06/07 sources accept `options(mpg.unit06.fig.path = "<temporary-figure-directory>/")` and `options(mpg.unit07.fig.path = "<temporary-figure-directory>/")` for isolated rendering. For Unit 7, copy `docs/assets/data/unit07/regression-example.csv` to `Data/regression-example.csv` beside the three Rmds. The older `selection-example.csv` remains available at its original URL. Unit 8 reads `Data/gam-example.csv`, with the download and provenance in `docs/assets/data/unit08/`. Unit 8 requires `mgcv` and accepts `mpg.unit08.fig.path`.

The two current Unit-12 sources accept `options(mpg.unit12.fig.path = "<temporary-figure-directory>/")` for isolated output. Their default `figures/` paths are portable; published asset URLs stay separate. The 09.11.2026 simplification retains historical model data/RNG and refreshes the changed curve, palette and class-count figures. Retired figure files remain available at their existing URLs.
