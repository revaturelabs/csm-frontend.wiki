# SWOTs Grid
## Description
The Swots Grid component is the component that handles displaying previews for each SWOT for an associate, alongside the author of the SWOT and the creation date. The SWOTs Grid allows SWOTs to be filtered by a date range, facilitating easy lookup. Additionally, the SWOTs Grid allows a user to view the details of each SWOT, by clicking on the appropriate button.
## Props
This component takes no props.
## Store
### swotReducer
#### `editable`
Updated by the SWOTs Grid when a user clicks on a SWOT to view it. If the trainer SWOT is clicked on, editable is set to `false`, otherwise it is set to `true`
#### `SWOT`
Updated by the SWOTs Grid when a user clicks on a SWOT to view it. The SWOTs Grid sets `SWOT` to hold the values of the SWOT being viewed.
#### `displaySwots`
Updated and read by the SWOTs Grid to filter the SWOTs shown by date.
#### `associate.swot`
Read by the SWOTs Grid to access the list of all SWOTs for an associate
#### `startDate`
Read by the SWOTs Grid to access the starting date for the filter
#### `endDate`
Read by the SWOTs Grid to access the ending date for the filter