QC Component takes a list of categories and scores from QC evaluations and creates a line chart. It displays an associate's performance in QC throughout the program, broken down by week. It is visible on both the /promotedlastweek and /editSWOT pages. It only loads when you open the accordion component that it sits in and disappears when you close the component. There is a placeholder image that is displayed while the component waits for data from it's parent component. The chart was created using the Chart.js library (https://www.chartjs.org/docs/latest/charts/line.html) and is styled using SASS. 

![QC Performance](https://i.ibb.co/yQ4NLxN/QC-Performance.png)

## Redux/State
The QC component does not use any state and receives all of its information through the props. 

## Props:
#### name
* String of associate's name to be displayed at top of chart. 
#### showNotes
* Boolean used to decide whether to display the notes from qc or not. 
#### qcSkills
* Array of strings used as the labels on the x-axis. 
#### qcData
* Array of integers used as the y-value. Ranges between 0-4
#### userID
* String used in all API calls. Typically user's email address.

## Arguments passed to chart
#### props.name
Associates name to be displayed
#### data
Array of points to be displayed in the chart. 
#### options
Parameters for some visual aspects of the chart. 
