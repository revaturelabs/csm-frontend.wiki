# Search Component - Searchable list
Warning: This component must have a list of strings stored in the categories field in the Redux store in order to populate a searchable list of DOM elements. In addition, this component must have an empty list of strings in the displayCategories field in the Redux store in order to create a list of displayed objects based on the current search query.
Note: When using this extensible component you should modify the categories and displayCategories fields to meet your code's readability requirements. However, you must update the useSelector and dispatch calls in this component; the useSelector, dispatch, and service call in the parent container SwotPage.js file; the categories.service.js call to the back-end; the back-end route that handles the /categories path, and file names.
## Description
Provides a text input that searches a list of strings and renders the associated DOM elements.
The search component is extensible. The service, dispatch, and selectors can be exchanged to create new entries that are searchable.
This component contains a complete testing suite.
How it works:
Upon entering the evaluations view, a useEffect event is triggered. This event queries the Caliber Staging Module's back-end controller, which queries the Spider Graph Data path in the Caliber API for spider graph data, line graph data, and the batch's curriculum. The category data is used to generate the categories input to this component. The displayCategories output of this component is displayed in the edit SWOT view. 
## Props
This component contains no props.
## Store
### Dispatches
#### swotReducer
##### `Categories - Selector`
Pulls the categories field from the Redux store in the SwotReducer.
Note: This selector must have information populated in the Redux store in order to create a searchable list of objects. The application will fail if the store does not have populated data.
##### `findPattern(event) - Function`
The findPattern function requires an onChange event to trigger it. Once triggered the input value of the search component is scrubbed for regular expressions. It is then searched against the list of categories populated in the Redux store and stores any strings that meet the substring match requirement. This display list is dispatched to the Redux store to display the selected list of elements.
##### `DisplayCategories - Dispatch`
Updates the redux store with matching categories.
## Sub-Components
### Semantic-UI-Components
#### Input
JSX `<Input id="search" fluid onChange={findPattern} icon="search" placeholder="Search..." />`

HTML `<div class="ui input"><input type="text" placeholder="Search..." /></div>`