# Display Associate Component Diagram

The Display Associate component holds all the basic associate information for the staging manager to review. Each is an accordion inside the Display Associates component that has batch level accordions. It houses the Evaluations component.

It is displayed on the 'Promoted Last Week' view.

## Diagram
![Display Associate Component](https://i.ibb.co/k5djRSR/Screen-Shot-2020-07-28-at-4-49-48-PM.png)

## State/Redux:
Due to the fact that it is utilized on the 'Promoted Last Week' view which houses dozens of DisplayAssociate components, it is impractical to utilize the Redux store for every associate. It does utilize the useState hook to keep track of independent variables that should not affect other DisplayAssociate components in the same view.

### `assocActiveIndex, setAssocActiveIndex()`
* `assocActiveIndex` holds an integer that keeps track of which Semantic UI accordion is open. 

## Props:
### `props.ind`
* `props.ind` is an integer that is used to keep track of the Semantic UI accordion index. 
* It is passed from the mapping of each associate in DisplayAssociates.

### `props.associate`
* `props.associate` is an object literal containing all of the data that is passed from the Display Associate component. 
* It includes the:
    * `associate.name` string 
    * `associate.userID` string

### `props.batchName`
* The `props.showYLabels` is a boolean that tracks whether or not the Y-axis labels of the chart should be visible or not.
* It is passed to the the QC component.

### `props.batchProDate`
* The `props.batchProDate` is a string that contains the date that a batch was promoted. 
* It is passed to the the QC component.

## Components:
> * [Evaluations](https://github.com/revaturelabs/csm-frontend/wiki/evaluationsComponent)
>> * [SpiderChart](https://github.com/revaturelabs/csm-frontend/wiki/spiderChartComponent)
>> * [QC](https://github.com/revaturelabs/csm-frontend/wiki/QC-Component)