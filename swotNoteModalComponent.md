# SWOT Notes Modal
## Description
The Swot Notes Modal is a modal that appears upon adding or editing a category in a SWOT section. It shows the name of the category and the notes for the category in that section.
## Props
### `name`: A string field that indicates the name of the SWOT section.
Valid values:
1. Strengths
2. Weaknesses
3. Opportunities
4. Threats
## Store
### swotReducer
#### currentNote
Updated by the SWOT notes modal upon a change to the text field on the modal. Set to empty string when the modal closes
#### toggle`section`Modal
Read by the SWOT notes modal to determine when the modal should be visible. Set to false by the modal when the modal closes
#### currentCategory
Read by the SWOT notes modal to display the current category. Set to empty string when the modal closes.
#### SWOT[`section`]
Updates list of the current SWOT section with category and notes when the `Add notes` button is pressed.