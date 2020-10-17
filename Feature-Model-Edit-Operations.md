## Deleting
### Default Deleting
By default, FeatureIDE will delete features by removing them and adding their children to their parent. This operation will only be used when the propositional logic of the feature model will not be affected. \
If this can not be guaranteed, a dialog with further options will be shown: \
![Deleting_dialog](https://github.com/sjvie/FeatureIDE/wiki/Assets/FeatureModelEditOperations/deleting_dialog.png)


### Deleting by Means of Slicing
There are several reasons why slicing may be needed when deleting a feature.

#### A feature is contained in constraints
If you want to delete a feature that is also contained in a (or several) constraint(s), then simply removing the feature from the constraint might change the propositional logic of the feature model.

**Example:**

![Deleting_slicing_constraints_before](https://github.com/sjvie/FeatureIDE/wiki/Assets/FeatureModelEditOperations/deleting_slicing_constraint_1.png)\
After deleting the feature _two_ using slicing: \
![Deleting_slicing_constraints_after](https://github.com/sjvie/FeatureIDE/wiki/Assets/FeatureModelEditOperations/deleting_slicing_constraint_2.png)\
The constraint was changed as _three_ was a mandatory child of _two_.
***
#### A feature has a different group than its parent
If the feature would simply be deleted and the children added onto the next feature above, the propositional logic of the feature model might change.

**Example:**

![Deleting_slicing_group_after](https://github.com/sjvie/FeatureIDE/wiki/Assets/FeatureModelEditOperations/deleting_slicing_group_1.png)\
After deleting the feature _one_ using slicing: \
![Deleting_slicing_group_after](https://github.com/sjvie/FeatureIDE/wiki/Assets/FeatureModelEditOperations/deleting_slicing_group_2.png)\
_Abstract\_0_ was added to keep the logic of the alternative group.
***

#### A feature is the root of the feature diagram and has multiple children
When deleting a root with multiple children a new single root is needed. When removing the root, there is no way to determine a new root among the children. Slicing will replace the former root with an abstract feature to preserve the propositional logic of the feature model.

**Example:**

![Deleting_slicing_root_before](https://github.com/sjvie/FeatureIDE/wiki/Assets/FeatureModelEditOperations/deleting_slicing_root_1.png)\
After deleting the feature _Root_ using slicing: \
![Deleting_slicing_root_after](https://github.com/sjvie/FeatureIDE/wiki/Assets/FeatureModelEditOperations/deleting_slicing_root_2.png)\
Abstract _NewRootFeature_ was added as no new single root could be determined.
***

For information on how slicing works, see [Slicing](https://github.com/FeatureIDE/FeatureIDE/wiki/Background:-Slicing).