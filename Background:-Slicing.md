<!-- Breadcrumb -->
[**Background**](https://github.com/FeatureIDE/FeatureIDE/wiki#background) » [**Background: Slicing**](https://github.com/FeatureIDE/FeatureIDE/wiki/Background:-Slicing)

If you want to delete a feature that is contained in a constraint, then simply deleting the feature out of the constraint would change the propositional logic of the feature model. This is a use case for slicing.\
With slicing a feature model is modified to contain a subset of its previous features. The algorithm preserves as much of the propositional logic as possible by adding, removing and modifying constraints. This is achieved by converting the feature model to an equivalent propositional formula from which features are removed. The changes in this formula are then applied to the actual feature model. This can also lead to new abstract features or existing features being modified.\
For more in-depth information about the slicing algorithm see [this paper](http://www.isf.cs.tu-bs.de/cms/team/thuem/papers/2016-SPLC-Krieter.pdf).

However, if that feature is deleted through the means of slicing, then the logic will be changed as little as possible. If you want to know more about how exactly slicing works you can read up more on it [here](http://www.isf.cs.tu-bs.de/cms/team/thuem/papers/2016-SPLC-Krieter.pdf).