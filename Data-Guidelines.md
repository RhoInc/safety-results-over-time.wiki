# Data Guidelines

The Safety Results Over Time chart is initialized with JSON data files that match the format created by [d3.csv()](https://github.com/d3/d3-3.x-api-reference/blob/master/CSV.md).
The chart expects an [ADaM-esque](https://www.cdisc.org/system/files/members/standard/foundational/adam/analysis_data_model_v2.1.pdf) data structure by default but can be customized to work with any dataset that contains one row per participant per time point per measure and includes the required columns specified below.

# Default Chart

The following columns are expected in a data file used to create an instance of the safety outlier explorer. A sample chart using this configuration is found [here](https://rhoinc.github.io/viz-library/examples/0008-safetyExplorer-default/safety-results-over-time/).

## Data Specification

| Settings Variable       | Description               | Default | Required? |
|:------------------------|:--------------------------|:--------|:----------|
| id_col                  | Unique Subject Identifier | USUBJID | Y         |
| time_settings.value_col | Visit Number              | VISITN  | Y         |
| measure_col             | Name of Measure or Test   | TEST    | Y         |
| value_col               | Result or Finding         | STRESN  | Y         |
| unit_col                | Units                     | STRESU  | Y         |

## Settings
No customization is needed to initialize a chart when the `data` object contains all default variables above.
Just pass an empty object (`{}`) for `settings` and initialize the chart like so: `safetyResultsOverTime('body', {}).init(data)`.

# Customized Chart with Queries
The following data specs and chart settings can be used to create a chart with several custom filters, including Sex, Race and Query Status. A sample chart using this configuration is found [here](https://rhoinc.github.io/viz-library/examples/0011-safetyExplorer-queries/safety-results-over-time/).

## Data Specification

| Settings Variable       | Description               | Default | Required? |
|:------------------------|:--------------------------|:--------|:----------|
| id_col                  | Unique Subject Identifier | USUBJID | Y         |
| time_settings.value_col | Visit Number              | VISITN  | Y         |
| measure_col             | Name of Measure or Test   | TEST    | Y         |
| value_col               | Result or Finding         | STRESN  | Y         |
| unit_col                | Units                     | STRESU  | Y         |
| groups / filter         | Sex                       | SEX     |           |
| groups / filter         | Treatment Arm             | ARM     |           |
| groups / filter         | Race                      | RACE    |           |
| filter                  | Site ID                   | SITEID  |           |
| filter                  | Query Flag ("Y" for yes)  | QUERYFL |           |

## Settings Object
```
  var settings =
            {time_settings:
                {value_col: 'VISIT'
                ,label: 'Visit'
                ,order: null // x-axis domain order (array)
                ,rotate_tick_labels: true
                ,vertical_space: 100}
            ,groups:
                [   
                    {value_col: 'NONE', label: 'None'}
                ,   {value_col: 'RACE', label: 'Race'}
                ,   {value_col: 'ARM' , label: 'Arm'}
                ,   {value_col: 'SEX' , label: 'Sex'}
                ]
            ,filters:
            [   {value_col: 'ARM', label: 'Arm'}
            ,   {value_col: 'SITEID', label: 'Site ID'}
            ,   {value_col: 'SEX', label: 'Sex'}
            ,   {value_col: 'RACE', label: 'Race'}
            ,   {value_col: 'QUERYFL', label: 'Open Query?'}]
            };
```