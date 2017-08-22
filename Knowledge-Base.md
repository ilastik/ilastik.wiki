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

## Unsorted remarks

## Multicut workflow

# Lazyflow

## Unsorted remarks

## `slot.py`