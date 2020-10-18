<!-- Breadcrumb -->
[**Background**](https://github.com/FeatureIDE/FeatureIDE/wiki#background) » [**Background: Slicing**](https://github.com/FeatureIDE/FeatureIDE/wiki/Background:-Slicing)

# When is Slicing Used?

* When deleting features from a feature model, slicing may be used to prevent undesirable effects. For more information see [Deleting](https://github.com/FeatureIDE/FeatureIDE/wiki/Feature-Model-Edit-Operations#deleting).

* In the context menu of a feature model in the package explorer at **FeatureIDE > Slice Feature Model** a subset of features can be chosen. A new feature model with this subset will then be created using slicing.

# What is Slicing?

If you want to delete a feature that is contained in a constraint, then simply deleting the feature out of the constraint would change the propositional logic of the feature model. This is a use case for slicing.


With slicing a feature model is modified to contain a subset of its previous features. The algorithm preserves as much of the propositional logic as possible by adding, removing and modifying constraints. This is achieved by converting the feature model to an equivalent propositional formula from which features are removed. The changes in this formula are then applied to the actual feature model. This can also lead to new abstract features or existing features being modified.


For more in-depth information about the slicing algorithm see [this paper](http://www.isf.cs.tu-bs.de/cms/team/thuem/papers/2016-SPLC-Krieter.pdf).
