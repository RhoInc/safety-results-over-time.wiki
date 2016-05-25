#Overview
ae-results-over-time is a JavaScript library, built using Webcharts ([1](https://github.com/RhoInc/Webcharts), [2](https://github.com/RhoInc/webcharts-wrapper-boilerplate)), that creates a chart showing population averages for lab measures, vital signs and other related measures during the course of a clinical trial. The chart uses the AdAM data standards by default, but can be customized to use any data set that is one record per measurement. Full details about chart configuration are [here](Configuration).


#Typical Usage
A typical chart created with ae-results-over-time looks like this when it is first loaded: 

![Example](https://github.com/RhoInc/safety-results-over-time/wiki/img/example.PNG)

The code to initialize the chart looks like this: 

```javascript

    var div = 'body';
    var settings = {       
        time_col: "VISITDY",
        measure_col: "test",
        value_col: "stresn",
        unit_col: "stresu"
    };

    var dataFile = 'labs_vitals.csv';
    d3.csv(dataFile, function (data){
        safetyResultsOverTime(div, settings).init(data);
    });
```

Click [here](http://bl.ocks.org/jwildfire/6387ba776f2f0d839e494db31775182a) to open an interactive version of the chart shown here. 

#Examples

- [Results over Time chart using Sample Data](http://bl.ocks.org/jwildfire/6387ba776f2f0d839e494db31775182a) 
- [Results over Time chart for ChartFoundry](http://bl.ocks.org/jwildfire/0bb966241f5b942a217d7268c92a223c) 