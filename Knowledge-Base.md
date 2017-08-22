related project: https://github.com/orgs/ilastik/projects/3

# Ilastik

## Applets

* `DataSelectionApplet` is initialized with `syncWithImageIndex=False`: `DataSelectionApplet` signals the workflow/shell to add/remove lanes. Other applets' slots are resized accordingly
* `BatchProcessingApplet`: has no top-level operator. Encapsulates the logic to drive the other applets
* Applets can be hidden from the applet bar setting `interactive=False`
* `AppletGuiInterface`: defines interface for multi-lane guis
  * Use for _normal_ multi-lane guis where image lanes are truly separate.
* `Applet.getMultiLaneGui`: class to provide all controls (applet gui, centralWidget, layerControls, and menu if applet has one).
* Mixin inheritance pattern has proven useful to combine guis that might also be used separately. E.g. `EdgeTrainingWithMulticutGui'
* Synchronization between applets is realized using slots in top-level operators
* `TopLevelOperator`: needs to implement three functions from `OpMultiLaneWrapper`
* `OpMultiLaneWrapper`: adds the concept of lanes

## Unsorted remarks

## Workflow

* `Workflow` is just a big `Operator`. Each `Applet` inside has its own top-level operator
* if no name is provided to a workflow, a _hacky_ name is constructed that is used for storage in the project file. displayName was added -> doesn't affect storage in project file
* `defaultAppletIndex`: index of the applet in `Workflow.applets` that is shown when a new project is opened
* `ROLE_NAMES`: mandatory names need to come first
* `imageNameListSlot`: must be overridden: should return a list of image names
* `workflow_cmdline_args`: whatever command line args that weren't consumed by main `ArgumentParser`
* `connectLane`: most important function, executed once a lane has been added to every applet
  * extra operators can be inserted between the applets here
  * logic for managing events between applets, or how applets affect one another should be added here
  * `DataExportApplet.topLevelOperator.getLane(laneIndex)`: the images to export have to be connected one-by-one


## Operator

* `getLane`: returns an object (view) of one specific internal operator in a `MultiLaneOperator` with the applet inputs connected

# Lazyflow

## Unsorted remarks

## `slot.py`