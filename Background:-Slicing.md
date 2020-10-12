<!-- Breadcrumb -->
[**Background**](https://github.com/FeatureIDE/FeatureIDE/wiki#background) » [**Background: Slicing**](https://github.com/FeatureIDE/FeatureIDE/wiki/Background:-Slicing)

<!-- Introduction -->
This page will go over the reasons as to why you might want to use slicing and why it is useful. 


#### A feature is contained in constraints
If you want to delete a feature that is also contained in a (or several) constraint(s), then simply deleting the feature out of the constraint would change the logic of the diagram. However, if that feature is deleted through the means of slicing, then the logic will be changed as little as possible. If you want to know more about how exactly slicing works you can read up more on it [here](http://www.isf.cs.tu-bs.de/cms/team/thuem/papers/2016-SPLC-Krieter.pdf).

#### A feature's children are an alternative/or group
Deleting a feature that has an alternative-group/or-group as children. If the feature would simply be deleted and the children added onto the next feature above some additional function would be lost (however, there might be cases where this is what you want to do, hence an additional option exists). The deleted feature will be replaced by an abstract feature to keep the tree-hierarchy intact.

#### A feature is the root of the feature diagram and has multiple children
Deleting a root with multiple children will replace it with an abstract feature as the feature diagram needs a single root. 


<!-- Examples --> 
### Examples:

* You want to delete a feature, that is not contained in a constraint and not a parent to an or-group or an alternative-group. This feature can be deleted without slicing.

* You want to delete a feature that is contained in a (or several) constraint(s). You can choose to delete this feature by slicing. The constraint(s) the feature is contained in will be changed but the change will alter the underlying logic of the feature diagram as little as possible.

* You want to delete a parent of an or-group or an alternative-group. You can choose to delete by slicing -> The feature will be replaced by an abstract feature to keep the functionality of the or/alternative-group and by doing so keep the logic of the feature diagram.
You can also choose to delete without slicing. Doing this will add the children of the deleted feature to the parent of the deleted feature. You will however lose the functionality of the or/alternative-group. 

