# SWOT Quadrant
## Description
The SWOT Quadrant is a representation of a section of the SWOT. It features the name of the section, as well as a table of the categories present in the section. It also contains the logic for handling the addition of a category via HTML5 drag and drop events.
## Props:
### `name`: A string field that indicates the name of the SWOT section
Valid values:
1. Strengths
2. Weaknesses
3. Opportunities
4. Threats

## Store:
### swotReducer
#### editable
Used by the SWOT Quadrant to determine whether the currently displayed SWOT is editable
#### dropDepth
Updated by the SWOT Quadrant when a draggable is brought into and out of the quadrant
#### dropZone
Updated by SWOT Quadrant to indicate which quadrant the draggable is hovering over
#### move
Updated by the SWOT Quadrant to indicate whether the draggable is a creation or a move from another SWOT section
#### currentNote
Updated by the SWOT Quadrant when an edit is detected by dropping a category over a section where that category is already present
#### currentCategory
Updated by the SWOT Quadrant to set which category is currently being edited/added.
#### `name`Modal
Updated by the SWOT Quadrant to cause the appropriate swotNoteModal to become visible on screen.
#### SWOT[`section`]
Updated by the SWOT Quadrant to cause a deletion of a category from a different SWOT section, when the category is being moved between sections, as well as used to delete a category from the current section's quadrant

## Sub-Components
### SwotNoteModal
Each SWOT Quadrant has an associated notes Modal that appears when a category is added or edited. 
### SwotQuadrantTable
Each SWOT Quadrant has an associated SWOT Quadrant Table that is used as a wrapper component for displaying the categories that are present within a SWOT Quadrant