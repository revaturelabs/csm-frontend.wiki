# Display Associates Component Diagram

The Display Associates component holds all the basic batch information, and houses all associates in that batch as Display Associate components, as well as tabs to filter which batches are shown, and a top nav bar. It utilizes the Semantic UI Accordion, Segment, Dropdown, and Menu components.

It is displayed on the 'Promoted Last Week' view.

## Diagram
TODO: Image

## State/Redux:
###`batchesState.batches`
* `batchesState.batches` holds an object literal that contains all the data returned from the `getBatch()` call. 
* It is used to populate the batch accordions.

### `manager`


### `activeIndex, setActiveIndex()`
* `activeIndex` holds an integer that keeps track of which Semantic UI accordion is open. 

## Components:
> * [DisplayAssociate](https://github.com/revaturelabs/csm-frontend/wiki/displayAssociateComponent)
>> * [Evaluations](https://github.com/revaturelabs/csm-frontend/wiki/evaluationsComponent)
>>> * [SpiderChart](https://github.com/revaturelabs/csm-frontend/wiki/spiderChartComponent)
>>> * [QC](https://github.com/revaturelabs/csm-frontend/wiki/QC-Component)