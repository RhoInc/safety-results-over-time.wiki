# Technical Documentation

## Functional Specifications

### Filter by Measure
This drop-down menu is used to filter the lab variable that is displayed in the chart. The default measure is set to the first variable in the data set, but the default value can be adjusted to any measure upon the project team's request. Users can select any pre-defined measure in this filter.  Selecting a measure will display the data points associated with that measure and will display the visits that the measure is collected at underneath the chart.
	
### Filter by pre-selected characteristics
The chart can be configured to have any number of data filters. Each specified filter has a drop-down menu that is used to filter the visit data that is displayed in the chart.

### Total Participants Shown
Displayed under the header, this statement provides the total number of participants in the data set in integers as well as the percentage of participants shown to one decimal place. In the default view, all participant data is included in the chart, or 100%, unless the project team requests otherwise. When filters are used, the data shown in the histogram is manipulated and the number of participant records shown at the top of the page may increase or decrease, depending on the variable selected. 
	
### Change y-axis
The chart contains a toggle that controls the display of the y-axis. Users can either view the y-axis data on a linear scale or a logarithmic scale. The y-axis displays the measure value at a given data point and manipulating it changes the scale associated with the reported measure values. Either linear or log can be chosen for a given measure, but the chart default is to show the y-axis on a linear scale.
	
### Hide visits with no data
The chart contains a toggle that controls the ability to show or hide visits with no data for a given measure. Users can opt to see visits that have associated data or opt to view all visits within a study. The default is set to hide visits without associated data.
	
### Box and Whisker Plots
The chart includes box and whisker plots to show the data distribution for a given measure. These plots show the data distribution for a data measure and can be added to the chart by clicking the box to the right of the Box plots text located above the chart. To take the plots away, the user can uncheck the box by clicking in it again. The box is checked by default, so the box and whisker plots appear when the chart is rendered.
	
### Violin Plots 
The chart includes violin plots to show the data distribution for a given measure. These plots show the data distribution for a data measure and can be added to the chart by clicking the box to the right of the Violin plots text located above the chart. To take the plots away, the user can uncheck the box by clicking in it again. The box is not checked by default, so the violin plots do not appear when the chart is rendered.

## Regression Tests
- Confirm that the filters are working as expected (Measure, Group): selecting a variable changes the plot values. Customize the chart to add the Group filter: {"groups":["SEX","RACE"]}
- Confirm that "Hide visits with no data" can be turned off so that visits with no data are shown in the chart when "no" is selected
- Confirm that "Hide visits with no data" can be turned on and removes the visits with no data when "yes" is selected
- Confirm that selecting the violin plot option causes violin plots to appear around the data ranges
- Confirm that selecting the box plot option causes box plots to appear around the data ranges
- Confirm that the # of enrolled/randomized participants is visible at the top of the page
- Confirm that hovering over a plot displays information about the data (N, Min, Median, etc.)
- Confirm that typing in a number into either the lower limit or upper limit control updates the y-axis domain accordingly.
- Confirm that the lower limit cannot be equal to or greater than the upper limit and the upper limit cannot be equal to or less than the lower limit. Entering this condition should cause the limits to flip automatically and always have the larger limit as the Upper Limit.
- Confirm that the Reset Limits button resets the y-axis to the minimum and maximum values in the data.