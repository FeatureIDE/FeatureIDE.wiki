TODO

The **constraint view** for **FeatureIDE-projects** is a new way to manage the constraints from your feature model. \
In this view all constraints from a feature model will be shown in a table.

![](https://github.com/oliviia12/FeatureIDE/wiki/ConstraintView/viewPicture.png)

## 1: how to open the constraint view

To open the constrant view just open your Eclipse with FeatureIDE and go to _**Window > Show View > Feature Model Constraints**_.

When you now open a feature model the constraints won't be visible in the feature diagram editor anymore. Instead you see them in the constraint view. If you close the constraint view, the constraints will be visible in the feature diagram editor again. 

## 2: how to manage constraints in the constraint view

The constraint view was added to FeatureIDE to give users a better way to manage projects with a large amount of constraints.
With this view it will be much easier to group, search for, edit constraint and more.

**searching for constraints:** \
You can search for constraints by using the searchbox. You can access the searchbox by pressing _CTRL + F_ or just click on it. You can also search by typing in regular expressions (RegEx). The RegEx used for this search is the standard Java RegEx that can be use on a string (in Java). See here for more information: _https://docs.oracle.com/javase/7/docs/api/java/util/regex/Pattern.html_ \
_**hint:** you may sort your constraints by adding hashtags to the beginning of the description._

**connection between features and constraints:** \
When selecting features in the feature diagram editor the constraint view will only show the constraints that are connected to this feature (i.e. constraints that contain the selected feature). This also works with multiple selection. \
On the other side, when you select a constraint in the constraint view, the connected features will be highlighted in the feature diagram editor. You can also use the "Focus on contained Features" function. This can be accessed when right clicking on a constraint and will collapse all features that are not connected with the constraint. 

## 3: helpful features

To support the user during his work, the constraint view got a lot of helpful features. With this features, editing constraints will be much easier and faster than before.

**constraint view context menu:** 

![](https://github.com/oliviia12/FeatureIDE/wiki/ConstraintView/contextMenuPicture.png)

The context menu is accessable by right-clicking on a constraint in the table.
All available functions there do the same as they do when you don't use the constraint view. Functions are:
* Create Constraint \
_creates a new constraint with the Constraint Dialog_
* Focus on contained Features \
_collapses all features instead of the ones that are connected with the selected constraint_
* Focus on Explanation \
_collapses all features that are not connected to the explanation
* Edit Constraint \
_edit the selected constraint with the Constraint Dialog_
* Delete \
_deletes the selected constraint (multiple selection possible)_

**constraint view toolbar:** 

![](https://github.com/oliviia12/FeatureIDE/wiki/ConstraintView/ToolBar.png)

The upper right toolbar contains following functions:
* Show/Hide Collapsed Constraints \
_Shows/Hides constraints that are connected to collapsed features (hide on default)_
* Refresh View \
_refreshes the view_
* Create Constraint \
_creates a new constraint with the Constraint Dialog_ 

To learn more about these functions, look here: _https://github.com/FeatureIDE/FeatureIDE/wiki/Feature-Model-Editor-Context-Menus_

**shortcuts:** \
Shortcuts exist for the following functions:
* set focus on the search box **[CTRL + F]**
* deselect the current selected constraint **[ESC]**
* Delete Constraint **[DEL]**
* Undo **[CTRL + Z]**
* Redo **[CTRL + SHIFT + Z]**
 



