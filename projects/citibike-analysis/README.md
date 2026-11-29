# New York, in motion — Citi Bike Analysis

**Understanding where people ride, when activity peaks, and how user groups differ.**

[Portfolio](../../README.md) · [GitHub repository](https://github.com/Chase7070/nyc-citibike-analysis) · [Analysis notebook](https://github.com/Chase7070/nyc-citibike-analysis/blob/main/notebooks/citibike-analysis.ipynb)

An individual University of Auckland INFOSYS 722 project combining data preparation, exploratory analysis, geographic visualization, and model evaluation. The portfolio edition includes refactored analysis code and updated evaluation, with changes documented in the source repository.

![Citi Bike trip-origin heatmap across Manhattan and surrounding areas](images/hotspots-hero.png)

*Departures during 5–11 May 2019. Hero adapted from the original report; map © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright).*

| Study window | Input trips | Cleaned trips | Origin locations |
| --- | ---: | ---: | ---: |
| 5–11 May 2019 | 439,804 | 439,445 | 782 |

Origin locations are distinct coordinate pairs, not station IDs. The source project records matching trip counts on the coursework extract and official study-week input.

## My contribution

I completed the original project individually, covering data preparation, PySpark inspection and cleaning, time-based features, exploratory analysis, geographic visualization, model experimentation, and interpretation in the project reports.

The current implementation shares analysis functions between the CLI and notebook, making cleaning, charts, mapping, and classification easier to reproduce.

## Findings from the study week

### Departures concentrate in a small share of locations

**79 of 782 origin locations account for 31.7% of cleaned departures.** Pershing Square North leads the station ranking with 3,542 departures, followed by Broadway & E 14 St with 3,329.

![Ten busiest start stations ranked by departures](images/top-stations.png)

These patterns identify places to investigate for rebalancing. Departures alone do not establish shortages; arrivals, available bicycles, and dock capacity would also be needed.

### Activity follows a daily rhythm

Trips peak around **08:00 and 17:00**, with 17:00 the busiest hour across the study week. The chart distinguishes weekend dates in gold.

![Daily trip volumes and combined hourly distribution](images/riding-patterns.png)

The pattern is consistent with commuting, but trip purpose was not directly observed. One week cannot establish seasonality or long-term demand.

### User groups differ in timing

**Subscribers account for 86.9% of cleaned trips.** Their morning and evening peaks contrast with broader afternoon activity among casual customers. Each curve is normalized to its own group’s total.

![Subscriber and Customer trip shares and normalized hourly patterns](images/user-behaviour.png)

These categories describe trips, not unique riders.

## Method and technical choices

| Stage | Tools and approach |
| --- | --- |
| Prepare | Python and pandas; chunked CSV reading to select the study week |
| Clean | Local PySpark DataFrames; duration, birth-year, hour, and coordinate rules with recorded counts |
| Explore | pandas and Matplotlib for station activity, temporal patterns, and user groups |
| Map | Folium weighted heatmap and station-name tooltips |
| Evaluate | scikit-learn classification with a chronological holdout and majority-class baseline |

Spark runs locally; cleaned records are collected to pandas at this dataset size. This demonstrates Spark-based preparation, without claiming cluster-scale performance. The original work included daily weather integration, but the public edition excludes weather data because its upstream provenance has not been verified.

## Classification: useful limits, not just accuracy

The current experiment predicts Subscriber versus Customer **after a trip**, using duration, hour, and origin coordinates. Training uses a seeded 50,000-trip sample from May 5–9; the holdout contains 137,706 trips from May 10–11.

| Model | Accuracy | Balanced accuracy | Macro F1 | Customer recall |
| --- | ---: | ---: | ---: | ---: |
| Majority baseline | 79.95% | 50.00% | 0.444 | 0.00% |
| Random forest | 81.62% | 56.72% | 0.572 | 15.17% |

Scores above use the coursework extract. Low Customer recall and modest improvement over baseline illustrate why accuracy alone is insufficient. Duration is only known after completion, so this is not a pre-trip forecasting model. See the [saved results](https://github.com/Chase7070/nyc-citibike-analysis/blob/main/docs/results.json) and [methodology notes](https://github.com/Chase7070/nyc-citibike-analysis/blob/main/docs/methodology.md) for evaluation details and corrections to earlier work.

## Explore the analysis

- [Notebook with saved outputs](https://github.com/Chase7070/nyc-citibike-analysis/blob/main/notebooks/citibike-analysis.ipynb)
- [Interactive map file](https://github.com/Chase7070/nyc-citibike-analysis/blob/main/docs/hotspots.html) — download and open in a browser; GitHub’s file viewer does not run it. Internet access is needed for tiles and libraries.
- [Local setup and reproduction](https://github.com/Chase7070/nyc-citibike-analysis#run-locally)
- [Data sources](https://github.com/Chase7070/nyc-citibike-analysis/blob/main/data/README.md) and [recorded validation](https://github.com/Chase7070/nyc-citibike-analysis/blob/main/docs/validation.md)

**Image source:** the public repository’s `assets/` directory. The hero is report-derived; the other three charts are generated analysis outputs. Raw CSVs and coursework PDFs are not copied into this portfolio. Trip data is subject to the [Citi Bike Data Sharing Policy](https://citibikenyc.com/data-sharing-policy); map attribution is retained above and in the image.

[Back to portfolio](../../README.md)
