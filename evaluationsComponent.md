# Evaluations Component Diagram

The evaluations component serves as a wrapper for the Spider Chart component, the QC component, and the View SWOTs button. It is responsible for making the `getEval()` call to the server, which makes a request to the `/employees/{userID}/evaluations` endpoint, and then passes on that information as props to each of its children components and the View SWOTs button.

It is displayed on the 'Promoted Last Week' view, as well as on the 'Edit Swot' view.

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
* The `qcSkills` array is generated during the `getEvals()` function. It contains an array of floating point values pulled from each `resp.data.qc.skill`.
* It is passed to the QC Component as an `qcSkills` property, where it is used in the data for the dataset in the line chart. It contains the technologies and skills associates were tested on.

### `qcData`, `setQCData()`
* It is passed to the QC Component as an `qcSkills` property, where it is used in the data for the dataset in the line chart. It contains the technologies and skills associates were tested on.

### `qcNotes`, `setQCNotes()`

## Props:
### `...` 
* ...