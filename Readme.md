# csm-frontend
- Frontend for Caliber Staging Module
- Built with React and Redux

## Getting Started
1. To get started run `npm install` to install dependencies and make sure port 3000 is available
2. Run `npm start` to start the application
3. To boot up the backend, check out [csm-backend](https://github.com/revaturelabs/csm-backend)

## File Structure Guide
------
```
 src
 └───styles
 │  │
 │  └───abstracts
 │  │  └───_variables.scss      // Global styling variables.
 │  │  │ 
 │  │  └───_mixins.scss         // Styling functions boilerplate.
 │  │  │ 
 │  │  └───_typography.scss     // Global typography mixin functions.
 │  │
 │  └───main.scss               // Organizes all abstract SCSS files.
 │
 └───components 
 │  │
 │  └───Categories
 │  │   └───Categories.js           // Renders categories as a member of the view swots view (page).
 │  │   │
 │  │   └───Categories.scss         // Styling for the categories component.
 │  │   │
 │  │   └───Categories.test.js      // Test suite for the categories component.
 │  │
 │  └───DisplayAssociates
 │  │   └───DisplayAssociates.js    // The base component for the promotedlastweek view.
 │  │   │
 │  │   └───DisplayAssociate.js     // Accordions for each associate.
 │  │   │
 │  │   └───DisplayAssociates.scss  // Promoted last week view base component styling.
 │  │
 │  └───Evaluations
 │  │   └───Evaluations.js          // Wrapper for Spider Chart and QC.
 │  │   │
 │  │   └───Evaluations.scss        // Styling for the Spider Chart and QC wrapper.
 │  │
 │  └───Login
 │  │   └───Login.js                // The base component for the login view.
 │  │   │
 │  │   └───Login.scss              // Styling for the login view.
 │  │
 │  └───QC
 │  │   └───qc.js                   // QC line graph container.
 │  │   │
 │  │   └───qc.css                  // Styling for the QC line graph container.
 │  │
 │  └───Search
 │  │   └───Search.js               // Renders objects based on a searchable list of string data.
 │  │   │
 │  │   └───Search.test.js          // Test suite for the search component.
 │  │
 │  └───SpiderCharts
 │  │   └───SpiderCharts.js         // Spider Chart radar graph wrapper component.
 │  │   │
 │  │   └───SpiderCharts.css        // Spider Chart radar graph wrapper styling.
 │  │
 │  └───SwotCategory
 │  │   └───SwotCategory.js         // Display component for a category and associated notes.
 │  │   │
 │  │   └───SwotCategory.test.js    // Test suite for a Swot Category object.
 │  │   │
 │  │   └───SwotCategory.scss       // Styling for a Swot Category object.
 │  │
 │  └───SwotCharts
 │  │   └───SwotCharts.js           // Accordion for associate spider graph and line graph data.
 │  │
 │  └───SwotNoteModal
 │  │   └───SwotNoteModal.js        // Component for capturing notes on a category.
 │  │
 │  └───SwotNotes
 │  │   └───SwotNotes.js            // General purpose notes section used in the Create a Swot view.
 │  │
 │  └───SwotPage
 │  │   └───SwotPage.js             // Top-level view component for '/editSwot' page
 │  │   │
 │  │   └───SwotPage.css            // Styling for the top-level component of the '/editswot' page
 │  │
 │  └───SwotQuadrant
 │  │   └───SwotQuadrant.js         // Droppable SWOT section component
 │  │   │
 │  │   └───SwotQuadrant.css        // Styling for the droppable SWOT section component.
 │  │
 │  └───SwotQuadrantTable
 │  │   └───SwotQuadrantTable.js    // Wrapper component for displaying categories in a SWOT section
 │  │
 │  └───SwotsBar
 │  │   └───SwotsBar.js             // Banner for managing the Create a SWOT view.
 │  │   │
 │  │   └───SwotsBar.css            // Create a Swot view banner styling.
 │  │
 │  └───SwotsGrid
 │  │   └───SwotsGrid.js            // Displays Swots in a mapped grid.
 │  │
 │  └───SwotTable
 │  │   └───SwotTable.js            // Wrapper component for the sections of a SWOT
 │  │   │
 │  │   └───SwotTable.css           // Styling for the SWOT wrapper.
 │  │
 │  └───ViewSwots
 │  │   └───ViewSwots.js            // Top-level component for the 'viewSwots' page
 │  │
 │  └───Routing
 │  │   └───Routing.js              // Establishes routes
 │  ...
 │
 └───reducers 
 │  │
 │  └───index.js                // Combined root reducer 
 │  │   
 │  └───batchReducer.js         // Contained reducer for batch data 
 │  │   
 │  └───evalReducer.js          // Contained reducer for Spider Chart & QC data 
 │  │
 │  └───managerReducer.js       // Contained reducer for manager data 
 │  │
 │  └───swotReducer.js          // Contained reducer for swot data 
 │  ...
 │
 └───services
 │  │
 │  └───associate.service.js     // Contained service to /employees endpoints
 │  │   
 │  └───batch.service.js         // Contained service to /batches endpoints       
 │  │   
 │  └───categories.service.js    // Contained service to /categories endpoints
 │  │   
 │  └───manager.service.js       // Contained service to /managers endpoints
 │  │   
 │  └───swot.service.js          // Contained service for posting a swot
 │  ...
 ...
```   