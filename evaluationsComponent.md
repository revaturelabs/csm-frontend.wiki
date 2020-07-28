# Evaluations Component Diagram

The evaluations component serves as a wrapper for the Spider Chart component, the QC component, and the View SWOTs button. It is responsible for making the `getEval()` call to the server, which makes a request to the `/employees/{userID}/evaluations` endpoint, and then passes on that information as props to each of its children components and the View SWOTs button.

It is displayed on the 'Promoted Last Week' view, as well as on the 'Edit Swot' view.

## Diagram
![technical Status and QC](https://i.ibb.co/5v6DfJR/technical-Status-And-QC.png)



## State/Redux:
Due to the fact that it is utilized on the 'Promoted Last Week' view which houses dozens of DisplayAssociate components that each house their own Evaluations component, it is impractical to utilize the Redux store for every associate. Instead, the Evaluations component uses the useState hook to manage its own state independently of all other associates. 

### `spiderLabels`, `setSpiderLabels()`
* The `spiderLabels` array is generated during the `getEvals()` function. It contains an array of strings pulled from each `resp.data.batch_spider.assessmentType`. 
* It is passed to the SpiderChart Component as a `spiderLabel` property, where it is used in the labels for the datasets in the radar chart.

### `batchSpiderData`, `setBatchSpiderData()`
* The `batchSpiderData` array is generated during the `getEvals()` function. It contains an array of floating point values pulled from each `resp.data.batch_spider.score`.
* It is passed to the SpiderChart Component as a `batchSpider` property, where it is used in the data for the batch dataset in the radar chart. It contains the batch average scores for each skill.

### `associateSpiderData`, `setAssociateSpiderData()`
* The `associateSpiderData` array is generated during the `getEvals()` function. It contains an array of floating point values pulled from each `resp.data.associate_spider.score`.
* It is passed to the SpiderChart Component as an `associateSpider` property, where it is used in the data for the associate dataset in the radar chart. It contains the associate scores for each skill.

### `qcSkills`, `setQCSkills()`
* The `qcSkills` array is generated during the `getEvals()` function. It contains an array of strings pulled from each `resp.data.qc.skill`.
* It is passed to the QC Component as a `qcSkills` property, where it is used in the data for the dataset in the line chart. It contains the technologies and skills associates were tested on.

### `qcData`, `setQCData()`
* The `qcData` array is generated during the `getEvals()` function. It contains an array of strings pulled from each `resp.data.qc.score`.
* It is parsed during the `getEvals()` function to rename any score that is not 'Superstar', 'Good', 'Average', or 'Poor' to 'Unnamed'.
* It is passed to the QC Component as a `qcData` property, where it is used in the data for the dataset in the line chart. It contains the evaluation score associates were given for each skill during QC.

### `qcNotes`, `setQCNotes()`
* The `qcNotes` object literal is generated during the `getEvals()` function. It contains an object from each `resp.data.qc`.
* It is passed to the QC Component as a `qcNotes` property, where it is used to populate the optional notes accordions with their skill name, score, and notes left by the QC team on that associate.

## Props:
### `props.associate`
* The `props.associate` is an object literal containing all of the data that is passed from the Display Associate component. 
* It includes the:
    * `associate.name` string 
    * `associate.userID` string

### `props.showYLabels`
* The `props.showYLabels` is a boolean that tracks whether or not the Y-axis labels of the chart should be visible or not.
* It is passed to the the QC component.

### `props.showNotes`
* The `props.Notes` is a boolean that tracks whether or not the notes accordion should be displayed or not.
* It is passed to the the QC component.