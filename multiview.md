# Multi organizational view
Here es a main enhencement proposal. The design is not completed...
## Purpose
The purpose is to allow to organize data in different ways.
By example, as you build a plan you can organize data according to the timeline of action realization but you can also want to separate action according to organizational units responsible of the realization of the actions.

The secondary view enables to create a hierachy in a special characterisitic (stakeholders in our case).
## What it looks like

![timeline organization](https://github.com/neoremi/TreeViewActionManagment/blob/master/screenshot/multiview1.png)......![stakeholder organization](https://github.com/neoremi/TreeViewActionManagment/blob/master/screenshot/multiview2.png)

## Key design elements
*views should be restrain to choicelist field
*building view implies to identify leaves and branches in the main treeview because manipulations on the main view should have impacts on secondary view according to this classification

### Main view management impacts:
* Change choice implies secondary view reorganization
* Drag a leaf element to consider this element as a detail of another leaf drive to suppress the leaf that becomes a branch in the secondary view
* Drag all the leaves of a branch drive to add the branch that becomes a leaf in the secondary view