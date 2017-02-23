# Data Guidelines

The Safety Results over Time is initialized with JSON data files that match the format created by [d3.csv()](https://github.com/d3/d3-3.x-api-reference/blob/master/CSV.md).
The chart expects an [ADaM-esque](https://www.cdisc.org/system/files/members/standard/foundational/adam/analysis_data_model_v2.1.pdf) data structure by default but can be customized to work with any dataset that contains one row per participant per time point per measure and includes the required columns specified below.

# Data Specification for Default Chart

The following columns are expected in a data file used to create an instance of Safety Results over Time.

| Settings Variable       | Description               | Default | Required? |
|:------------------------|:--------------------------|:--------|:----------|
| id_col                  | Unique Subject Identifier | USUBJID | Y         |
| time_settings.value_col | Visit Number              | VISITN  | Y         |
| measure_col             | Name of Measure or Test   | TEST    | Y         |
| value_col               | Result or Finding         | STRESN  | Y         |
| unit_col                | Units                     | STRESU  | Y         |

No customization is needed to initialize a chart when the `data` object contains all default variables above.
Just pass an empty object (`{}`) for `settings` and initialize the chart like so: `safetyResultsOverTime('body', {}).init(data)`.
