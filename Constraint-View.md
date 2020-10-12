The **constraint view** for **FeatureIDE-projects** is a new way to manage the constraints from your feature model. \
In this view all constraints from a feature model will be shown in a table.

![](https://github.com/oliviia12/FeatureIDE/wiki/ConstraintView/viewPicture.png)

## How to open the constraint view

To open the constrant view just open Eclipse with FeatureIDE and go to _**Window > Show View > Feature Model Constraints**_.

When you now open a feature model the constraints won't be visible in the feature diagram editor anymore. Instead you see them in the constraint view. If you close the constraint view, the constraints will be visible in the feature diagram editor again. 

## How to manage constraints in the constraint view

The constraint view was added to FeatureIDE to give users a better way to manage projects with a large amount of constraints.
With this view it is much easier to group, search for, edit constraints and more.

**Searching for constraints:** \
You can search for constraints by using the search box. You can access the search box by pressing _CTRL + F_ or just click on it. You can also search by typing in regular expressions (RegEx). The RegEx used for this search is the standard Java RegEx that can be used on a string (in Java). See here for more information: _https://docs.oracle.com/javase/7/docs/api/java/util/regex/Pattern.html_ \

**Sorting the constraints:** \
You can sort the constraints by clicking on the header of one of the columns in the constraint view. This way you can sort by either the name of the constraint or the description. Clicking on the header again reverses the sorting order.

**Connection between features and constraints:** \
When selecting features in the feature diagram editor the constraint view will only show the constraints that are connected to this feature (i.e. constraints that contain the selected feature). This also works with multiple selections. \
On the other side, when you select a constraint in the constraint view, the connected features will be highlighted in the feature diagram editor. You can also use the "Focus on contained Features" and "Focus on Explanation" function. These can be accessed when right clicking on a constraint and will collapse all features that are not connected with the constraint or all features that are not part of the explanation.

## Other features

**Context menu:** 

![](https://github.com/oliviia12/FeatureIDE/wiki/ConstraintView/contextMenuPicture.png)

The context menu is accessable by right-clicking a constraint in the table.
Functions are:
* Create Constraint \
_creates a new constraint with the constraint dialog_
* Focus on contained Features \
_collapses all features that are not connected to the selected constraint_
* Focus on Explanation \
_collapses all features that are not connected to the explanation_
* Edit Constraint \
_edit the selected constraint with the constraint dialog_
* Delete \
_deletes the selected constraint (multiple selection possible)_

**Constraint view toolbar:** 

![](https://github.com/oliviia12/FeatureIDE/wiki/ConstraintView/ToolBar.png)

The upper right toolbar contains following functions:
* Create Constraint \
_creates a new constraint with the constraint dialog_ 
* Refresh View \
_refreshes the view_
* Show/hide Collapsed Constraints \
_shows/hides constraints that are connected to collapsed features_

To learn more about these functions, look here: _https://github.com/FeatureIDE/FeatureIDE/wiki/Feature-Model-Editor-Context-Menus_

**Key bindings:** \
Key bindings exist for the following functions:
* Set focus on the search box **[CTRL + F]**
* Deselect the current selected constraint **[ESC]**
* Delete constraint **[DEL]**
* Undo **[CTRL + Z]**
* Redo **[CTRL + SHIFT + Z]**