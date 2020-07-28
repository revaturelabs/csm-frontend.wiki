# Evaluations Component Diagram

The evaluations component serves as a wrapper for the Spider Chart component, the QC component, and the View SWOTs button. It is responsible for making the `getEval()` call to the server, which makes a request to the `/employees/{userID}/evaluations` endpoint, and then passes on that information as props to each of its children components and the View SWOTs button.

It is displayed on the 'Promoted Last Week' view, as well as on the 'Edit Swot' view.

## TODO: Add image of view with component Labels

## State/Redux:
Due to the fact that it is utilized on the 'Promoted Last Week' view which houses dozens of DisplayAssociate components that each house their own Evaluations component, it is impractical to utilize the Redux store for every associate. Instead, the Evaluations component uses the useState hook to manage its own state independently of all other associates. 

### `spiderLabels`, `setSpiderLabels()`
* The `spiderLabels` array is generated during the `getEvals()` function. It contains an array of strings pulled from each `resp.data.batch_spider.assessmentType`. 
* It is passed to the SpiderChart Component as a spiderLabel property, where it is used in the labels for the datasets in the radar chart.

### `batchSpiderData`, `setBatchSpiderData()`

### `associateSpiderData`, `setAssociateSpiderData()`

### `qcSkills`, `setQCSkills()`

### `qcData`, `setQCData()`

### `qcNotes`, `setQCNotes()`

## Props:
### `...` 
* ...