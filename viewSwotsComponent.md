# View Swots
## Description
View Swots is the base component for the /viewSWOTs page view. It manages access to the route, as well as creating the page's sub-components
## Props
This component takes no props
## Store
### swotReducer
#### `currentAssociate`
Read by the View Swots component to ensure an associate has been chosen, otherwise View Swots redirects the user back to /promotedlastweek
## Sub-Components
### SwotsBar
Header component for the /viewSwots page displaying relevant associate info, as well as the date filtering for SWOTs
### SwotsGrid
Component for displaying a preview of each SWOT for an associate, sorted in reverse chronological order