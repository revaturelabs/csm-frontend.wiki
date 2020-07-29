# SWOT Page
## Description
Overall page view component for creating a SWOT.
## Props
This component takes no props.
## Store
### managerReducer
#### `username`
Read by the SWOT Page to add the logged in user as the author of a newly created SWOT
### swotReducer
#### SWOT
Updated by the SWOT Page to clear all fields when navigating away from the page. Also updates the author of the current SWOT
#### `currentAssociate`
Read by the SWOT Page to display the associate's name, as well as passing the necessary data to SWOT Charts. Utilizes the associate ID to facilitate the POST request for a new SWOT. Dispatches updated associate following successful POST request.
#### `categories`
Reads in categories from the back end and sets them in the state
#### `batchTopics`
List of topics the associate's batch was trained on, used to raise relevant categories to top of categories list.
#### `editable`
Read by the SWOT Page to determine if the currently viewed SWOT is editable. If not, removes the SWOT Charts component
## Sub-Components
### Categories
List of skill categories in the Caliber database
### SWOT Table
Wrapper component for the SWOT sections
### SWOT Notes
Component for storing overall notes in a SWOT
### SWOT Charts
Component for displaying evaluation data on the SWOT page
