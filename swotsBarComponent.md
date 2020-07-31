# SWOTs Bar Component - Associate Information, SWOT Creation, and Date Filtering
Warning: This component must have an empty array of SWOT objects to filter, which is stored in the displaySwots field in the Redux store's swotReducer.

## Description
The Swots Bar Component displays the associate's name, batch id, a create SWOT button, and filter by start to end date input fields. This allows a Staging Manager to filter SWOTs based on relevance or time period.

How it works:
Upon entering the view SWOTs page, the SWOTs bar provides an interface to create and filter SWOTs along with displaying the associate's name and batch id. The start date initializes to 14 days prior to the batch graduation date in the Evaluations useEffect function. The start date, end date, and current associate are imported in to this component from the Redux store swotReducer. Dates are rounded to the nearest day, which prevents SWOTs from generating multiple reports in the same day. However, a SWOT report will be generated every day that it is edited.

When a user selects a date the JavaScript date is rounded and filtered so that the start date may not be after the end date and the end date may not be before the start date.

In the event that a user presses the back button or uses the provided back button the default behavior of the back button is prevented within the browser. The associate, start date, and end date are reset to their default values, and the history receives a push to the promoted last week page. the useHistory function handles the push and pop events associated with this single push.

Pressing the create a SWOT button triggers the addSwot function, which is an onClick event. The data for a new SWOT is generated, the state of the SWOT becomes editable, and the newly generated SWOT object is updated in the Redux store, swotReducer, finally the history receives a push to the editSWOT view.

## Props
This component contains no props.
## Variables & Functions
### `startDate -  Selector`
The startDate variable contains a JavaScript date object initialized to 14 days prior to the batch graduation date. This date object is stored in the Redux store's swotReducer in the startDate field.
### `endDate - Selector`
The endDate variable cotains a JavaScript date object initialized to the current date. This date object is stored in the Redux store's swotReducer in the endDate field.
### `associate - Selector`
The associate object is initialized in the Evaluations.js file in the useEffect function. The associate object is stored in the Redux store's swotReducer and is required to render the SwotsBar. The associate object is stored in the Redux store's swotReducer in the associate field.
### `roundDate - Function`
The round date function takes a date and removes the hours, minutes, seconds, and milliseconds using modular arithmetic.
date = new Date() % (24 * 60 * 60 * 1000);
### `filter - Function`
The filter function filters swots for display. The start and end date set the range to display selected SWOTs.
roundDate(new Date(swot.date_created))>= roundDate(new Date(start)) && roundDate(new Date(swot.date_created)) <= roundDate(new Date(end))

## Sub-Components
### Semantic-UI-Components
#### Input
JSX `<Input id="search" fluid onChange={findPattern} icon="search" placeholder="Search..." />`

HTML `<div class="ui input"><input type="text" placeholder="Search..." /></div>`