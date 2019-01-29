# Functional Specifications

## Filter by Measure
This drop-down menu is used to filter the lab variable that is displayed in the chart. The default measure is set to the first variable in the data set, but the default value can be adjusted to any measure upon the project team's request. Users can select any pre-defined measure in this filter.  Selecting a measure will display the data points associated with that measure and will display the visits that the measure is collected at underneath the chart.
	
## Filter by pre-selected characteristics
The chart can be configured to have any number of data filters. Each specified filter has a drop-down menu that is used to filter the visit data that is displayed in the chart.

## Total Participants Shown
Displayed under the header, this statement provides the total number of participants in the data set in integers as well as the percentage of participants shown to one decimal place. In the default view, all participant data is included in the chart, or 100%, unless the project team requests otherwise. When filters are used, the data shown in the histogram is manipulated and the number of participant records shown at the top of the page may increase or decrease, depending on the variable selected. 
	
## Set Y-axis Limits
Users are able to adjust the lower limit of the y-axis by manipulating the input within the Lower Limit box. Users are able to adjust the upper limit of the y-axis by manipulating the input within the Upper Limit box. Each limit box has up and down arrows to adjust the value of the box by 1. Users can select an arrow to change the input or delete the current value in the box and type in a new value. When typing in a value, users must click outside of the box to apply the changes. When a user manipulates a y-axis limit, the y-axis on the chart below the controls will reflect the change.

## Reset Y-axis limits
Users can change the upper and lower y-axis limits back to the default values for a measure by selecting the "Reset Limits" button. Pressing the button will erase the current values in the upper and lower limit boxes and replace them with defaults. The chart below will also reflect the changes and will show the default axes.
	
## View Visits Without Data
Users can select the checkbox to view visits that do not contain data. Checking the box will show a timepoint for the visit. Unchecking the checkbox will hide the timepoint for visits without data; visits without data are hidden on default.

## View Unscheduled Visits
Users can select the checkbox to view data that is not associated with a scheduled visit. Checking the box will show a timepoint for the unscheduled visit and its associated data. Unselecting the checkbox will hide the unscheduled visit timepoint and its data; unscheduled visits are hidden on default.
	
## Box and Whisker Plots
The chart includes box and whisker plots to show the data distribution for a given measure. These plots show the data distribution for a data measure and can be added to the chart by clicking the box to the right of the Box plots text located above the chart. To take the plots away, the user can uncheck the box by clicking in it again. The box is checked by default, so the box and whisker plots appear when the chart is rendered.
	
## Violin Plots 
The chart includes violin plots to show the data distribution for a given measure. These plots show the data distribution for a data measure and can be added to the chart by clicking the box to the right of the Violin plots text located above the chart. To take the plots away, the user can uncheck the box by clicking in it again. The box is not checked by default, so the violin plots do not appear when the chart is rendered.

# Regression Tests
- Confirm that the number and percentage of participants is displayed
- Confirm that the filters are working as expected (Measure, Group): selecting a variable changes the plot values. Customize the chart to add the Group filter: {"groups":["SEX","RACE"]}
- Confirm that when a grouping is selected, the order of box/violin plots for each x-axis value match the group order in the legend.
- Confirm that checking the "Visits without data" checkbox shows a timepoint for visits with no associated data points
- Confirm that unchecking the "Visits without data" checkbox hides the timepoint for visits with no associated data points
- Confirm that checking the "Unscheduled visits" checkbox shows a timepont for unscheduled visits and their associated data
- Confirm that unchecking the "Unscheduled visits" checkbox hides the timepoint for unscheduled visits and their associated data 
- Confirm that selecting the violin plot option causes violin plots to appear around the data ranges
- Confirm that selecting the box plot option causes box plots to appear around the data ranges
- Confirm that checking the Outliers checkbox causes results outside the 5th and 9th percentiles (i.e. results outside the horizontal lines of box plots) to be displayed in the chart.
- Confirm that Outlier points are clearly visible in the chart, even with Violin plots selected and that hovering on an outlier causes it to expand.
- Confirm that unchecking the Outliers checkbox hides the outliers from the chart.
- Confirm that the # of enrolled/randomized participants is visible at the top of the page
- Confirm that hovering over a plot displays a tooltip with information about the data (N, Min, Median, etc.). Verify that 
Min and Max have the lowest precision; 5th %, Q1, Median, Q3, 95th %, and Mean have precision to one more decimal place than the lowest precision; and StDev has precision to two more decimal places than the lowest precision.
- Confirm that typing in a number into either the lower limit or upper limit control updates the y-axis domain accordingly.
- Confirm that the lower limit cannot be equal to or greater than the upper limit and the upper limit cannot be equal to or less than the lower limit. Entering this condition should cause the limits to flip automatically and always have the larger limit as the Upper Limit.
- Confirm that a Scale radio control appears next to the y-axis limit controls with two options, linear and log, and that selecting either radio button updates the scale of the y-axis updates as expected.
- Confirm that Y-axis tick labels do not overlap for any measure plotted on a log scale.
- Confirm that the Reset Limits button resets the y-axis to the minimum and maximum values in the data.
- Confirm that the unit value for a given measure is appended to the measure in the Measure dropdown and in the y-axis label.
- Confirm that you can update the Unit (setting: unit_col) to a nonexistent variable name in CAT and re-render the chart, where the chart should behave identically, except units are not appended to the options in the Measures filter, or to the y-axis label.
- Confirm that you can update the start_value setting for a Measure to have the Measure dropdown default to displaying a measure that is not the first one alphabetically in the list.
- Confirm that you can update the start_value setting for a Measure to have a non-existent Measure and chart will handle it and display an existing measure by default instead. Verify that a warning is written to the console explaining that the specified measure does not exist.
- Confirm that you can specify a group variable (ARM, SEX, etc.) as well as a group label (Treatment Group, Sex, etc.) in CAT and that the group labels, and not the group variable names) appear in the Group dropdown, as well as in the legend label.
- Confirm that adding a non-existant group variable/label gets handled by the chart and the group label/name is not actually displayed in the Group dropdown.
- Confirm that group-by labels corresponding to duplicate group-by variables do not appear in the group-by dropdown, even if the labels differ.