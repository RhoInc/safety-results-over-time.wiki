# Overview

The most straightforward way to customize the Safety Results over Time is by using a configuration object whose properties describe the behavior and appearance of the chart.
Since the Safety Results over Time is a Webcharts `chart` object, many default Webcharts settings are set in the [defaultSettings.js file](https://github.com/RhoInc/safety-results-over-time/blob/master/src/defaultSettings.js) as [described below](#Webcharts-Settings).
Refer to the [Webcharts documentation](https://github.com/RhoInc/Webcharts/wiki/Chart-Configuration) for more details on these settings. 

In addition to the standard Webcharts settings several custom settings not available in the base Webcharts library have been added to the Safety Results over Time to facilitate data mapping and other custom functionality.
These custom settings are described in detail below.
All defaults can be overwritten by users.







# config
`object`

an object whose properties describe the chart in its entirety, including axes, labels, marks to be drawn, etc.





## config.id_col
`string`

field in the `data` object containing the unique ID for the participant

**default:** `"USUBJID"`




## config.time_settings
`object`

x-axis specification



### time_settings.value_col
`string`

field in the `data` object containing the timing of the measure

**default:** `'VISITN'`



### time_cols[].label
`string`

x-axis label

**default:** `'Study Day'`, `'Visit Number'`, `'Visit'`



### time_settings.order
`string`

x-axis order

**default:** `null` (Webcharts will attempt to sort `time_settings.value_col` appropriately)



### time_cols[].rotate_tick_labels
`boolean`

rotate x-axis tick labels 45°?

**default:** `false`



### time_cols[].vertical_space
`number`

vertical offset to from bottom of chart to create space for rotated tick labels

**default:** `0`





## config.measure_col
`string`

field in the `data` object containing the name of the outcome (example values: 'Temperature', 'Red blood cell count', 'Sodium')

**default:** `"TEST"`





## config.value_col
`character`

field in the `data` object containing numeric results; non-numeric values found in the data are removed with a notification thrown to the log

**default:** `"STRESN"`





## config.unit_col
`string`

field in the `data` object containing the units for the values specified in `config.measure_col` (example values: '°C', 'x10¹²/L', 'mmol/L')

**default:** `"STRESU"`





## config.start_value
`string`

value of `config.measure_col` to be rendered in the histogram and shown in the measures control when the page loads

**default:** `null` (first value in data)





## config.groups
`array`

array of objects specifying fields in the data by which to stratify the chart



### groups[].value_col
`string`

field in the `data` object containing a discrete set of values by which to stratify the chart

**default:** `'NONE'`



### groups[].label
`string`

group label

**default:** `'None'`





## config.filters
`array`

array of objects defining categorical data filters to be included with the histogram

**default:** `null`




### filters[].value_col
`character`

field in the `data` object to be used for the filter; all values treated as categorical




### filters[].label
`character`

filter label





## config.boxplots
`boolean`

display box plots?

**default:** `true`





## config.violins
`boolean`

display violin plots?

**default:** `false`





## config.missingValues
`array`

array of values for the `config.value_col` field in the `data` object that should be parsed as missing when rendering the chart

**default:** `['', 'NA', 'N/A']`







# Webcharts Settings

Many Webcharts appearance settings are set by default in the [defaultSettings.js file](https://github.com/RhoInc/safety-results-over-time/blob/master/src/defaultSettings.js). Defaults are as follows, and can be overwritten by the user: 

```javascript

  //Standard webcharts settings
    x: {
        column: null, // set settings.time_settings.value_col
        type: 'ordinal',
        label: null,
        behavior: 'flex',
        sort: 'alphabetical-ascending',
        tickAttr: null
    },
    y: {
        column: null, // set to settings.value_col
        type: 'linear',
        label: null,
        behavior: 'flex',
        stat: 'mean',
        format: '0.2f'
    },
    marks: [{
        type: 'line',
        per: null, // set to settings.groups[0].value_col
        attributes: {
            'stroke-width': 2,
            'stroke-opacity': 1,
            'display': 'none'
        }
    }],
    legend: {
        mark: 'square'
    },
    color_by: null, // set to settings.groups[0].value_col
    resizable: true,
    gridlines: 'y',
    aspect: 3

```
