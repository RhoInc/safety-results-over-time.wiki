#Overview
ae-results-over-time is a JavaScript library, built using Webcharts ([1](https://github.com/RhoInc/Webcharts), [2](https://github.com/RhoInc/webcharts-wrapper-boilerplate)), that creates a chart showing population averages for lab measures, vital signs and other related measures during the course of a clinical trial. The chart uses the AdAM data standards by default, but can be customized to use any data set that is one record per measurement. Full details about chart configuration are [here](Configuration).


#Typical Usage
A typical chart created with ae-timelines looks like this when it is first loaded: 

![Summary View](https://github.com/RhoInc/ae-timelines/wiki/img/summary.png)

Clicking on an individual participant id (a label on the y-axis) opens a participant view like this: 
![Detail View](https://github.com/RhoInc/ae-timelines/wiki/img/detail.png)

The code to initialize the chart looks like this: 

```javascript

var div = 'body';
var settings = {
        legend: {
            order: ['MILD', 'MODERATE', 'SEVERE', 'NA'],
            location:"right"
        },
        colors: ['green', '#ffff33', 'red', '#444'],
        stdy_col: 'AESTDY', //Overwrites default AdAM value
        endy_col: 'AEENDY', //Overwrites default AdAM value
        date_format:"%Y-%m-%d" //Overwrites default value
    };

    var dataFile = 'ae_explorer.csv';
    d3.csv(dataFile, function (data){
        var plot = aeTimelines(div, settings).init(data);
    });
```

Click [here](https://bl.ocks.org/jwildfire/raw/9865b8e7761f28a8a1557622d93ffbde/) to open an interactive version of the chart shown here. 

#Examples

- [Timeline using Sample Data](https://bl.ocks.org/jwildfire/raw/9865b8e7761f28a8a1557622d93ffbde/)

