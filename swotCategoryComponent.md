# SWOT Category
## Description
A SWOT Category is the display component for a category and its associated notes in the SWOT section. It features a button for editing the notes, as well as a button for deletion. It also contains the functionality for dragging categories between sections.
## Props
### `category`
The name of the category that is being displayed
### `note`
The current notes associated with the category
### `name`
The name of the current SWOT section.
### `editHandler`
Callable function for handling editing category notes
### `deleteHandler`
Callable function for handling the deletion of category notes
## Store
### swotReducer
#### `editable`
A variable that designates whether the currently viewed SWOT is editable. If false, the SWOT Category removes the functionality of the edit and delete buttons.
#### currentNote
Updated by the SWOT Category when the category captures the `onDragStart` event
#### currentCategory
Updated by the SWOT Category when the category handles an edit or delete.