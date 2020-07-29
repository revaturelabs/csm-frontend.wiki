# Display Associates Component Diagram

The Display Associates component holds all the basic batch information, and houses all associates in that batch as Display Associate components, as well as tabs to filter which batches are shown, and a top nav bar. It utilizes the Semantic UI Accordion, Segment, Dropdown, and Menu components.

It is displayed on the 'Promoted Last Week' view.

## Diagram
![Display Associates Component](https://i.ibb.co/Tw8qSVW/Display-Associates.png)

## State/Redux:
### `batchesState.batches`
* `batchesState.batches` holds an object literal that contains all the data returned from the `getBatch()` call.
* It is dispatched to the batches reducer.
* It is used to populate the batch accordions.

### `manager`
* `manager` holds an object literal that contains all of the data returned from the `login()` call. 
* If no manager is currently in state, `manager` is dispatched from the `sessionStorage loggedUser` variable, which is also set during the `login()` call to persist the data.
* It is used to filter batches by the manager that is assigned to them in the `newFilter()` and `handleFilter()` functions.

### `activeIndex, setActiveIndex()`
* `activeIndex` holds an integer that keeps track of which Semantic UI accordion is open. 

## Components:
> * [DisplayAssociate](https://github.com/revaturelabs/csm-frontend/wiki/displayAssociateComponent)
>> * [Evaluations](https://github.com/revaturelabs/csm-frontend/wiki/evaluationsComponent)
>>> * [SpiderChart](https://github.com/revaturelabs/csm-frontend/wiki/spiderChartComponent)
>>> * [QC](https://github.com/revaturelabs/csm-frontend/wiki/QC-Component)