# Spider Chart Component Diagram

The spider chart component displays an associates average scores calculated from quizzes and other graded material during training. It represents the qualifications obtained in each one of the technologies learned during the training time. Its purpose is to allow staging managers to review an associate's performance while creating a SWOT for that associate. They are displayed by skill category, e.g. 'Java', '.Net', etc. 

The spider chart is always a subcomponent of the Evaluations Component. It is displayed on the 'Promoted Last Week' view, as well as on the 'Edit Swot' view.

![Spider Chart](https://i.ibb.co/dMqCCwR/spider-Chart.png)

## State/Redux:
This component does not write or utilize any form of state. It relies on the Evaluation component to make the `getEval()` call to the server and pass it props. 

## Props:
### `name` 
* Populated with the string `props.associate.name` from `Evaluation.js`.
* Used to label the associate dataset in the object literal `data`. Found at `data.datasets.label`.

### `spiderLabels`
* Populated with the array `spiderLabels` generated inside the useEffect in `Evaluations.js`. Contains a list of all strings `assessmentType` values returned from the `getEvals()` response. 
* Used to label each point in the object literal `data`. Found at `data.labels`.

### `batchSpider`
* Populated with the array `batchSpiderData` generated inside the useEffect in `Evaluations.js`. Conatains a list of floating points `score` found in the array of object literals s`batch_spider` returned from the `getEvals()` response.

### `associateSpider`
* Populated with the array `associateSpiderData` generated inside the useEffect in `Evaluations.js`. Conatains a list of floating points `score` found in the array of object literals `associate_spider` returned from the `getEvals()` response.

## Radar Chart from Charts.js
The spider chart utilizes [jerairrest's](https://github.com/jerairrest) [react-chartjs-2](https://github.com/jerairrest/react-chartjs-2), which is a react wrapper for Chart.js. The spidar chart utilizes the `Radar` component. More information about how to implement data and options with the radar graph can be found on [Chart.js's documentation](https://www.chartjs.org/docs/latest/charts/radar.html).

### `data`
The `data` variable is a json object used to populate data in the Radar component. It is passed to the Radar as a `data` property.

The following tables list the top level keys for the object. For more information, please review the Chart.js documentation.

| key | value | type | description |
| --- | ----- | ---- | ----------- |
| `labels`  | `props.spiderLabels`  | array | Contains an array string labels for each arm of the radar chart. |
| `datasets` | n/a | array of object literals | Contains a array of object literals. Each object literal represents a set of points on the radar chart. `dataset[0]` is the set for individual associate data, `dataset[1]` is the set for the batch averages. |

### `options`
The `object` variable is a json object used to set style settings for the Radar component. It is passed to the Radar as an `options` property.

Please review the Chart.js documentation for more information.