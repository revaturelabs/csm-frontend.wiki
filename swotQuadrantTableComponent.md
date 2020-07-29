# SWOT Quadrant Table
The SWOT Quadrant Table is a wrapper component for SWOT categories. It features a table that displays all categories in a SWOT section.
## Props
### `name`
Name is the name of the SWOT section. Passed on to each SWOT Category.
### `editHandler`
Handler function for editing a SWOT Category. Passed on to each SWOT Category.
### `deleteHandler`
Handler function for deleting a SWOT Category. Passed on to each SWOT Category.
## Store
### swotReducer
#### SWOT[`section`]
Used by the SWOT Quadrant table to access all the SWOT categories for the SWOT section.
## Sub-Components
### SWOT Category
Display component for a category and its associated notes in a SWOT section.