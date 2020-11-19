<!-- Breadcrumb -->
[**Background**](https://github.com/FeatureIDE/FeatureIDE/wiki#background) » [**Background: Partial Feature Projects**](https://github.com/FeatureIDE/FeatureIDE/wiki/Background:-Partial-Feature-Projects)

<!-- Introduction -->
FeatureIDE supports the derivation of subset software product lines through Partial Feature Projects with [FeatureHouse](https://github.com/FeatureIDE/FeatureIDE/tree/develop/plugins/de.ovgu.featureide.core.featurehouse) and [Antenna](https://github.com/FeatureIDE/FeatureIDE/tree/develop/plugins/de.ovgu.featureide.core.antenna). In this article, we explain what a Partial Feature Project is and how it is created in FeatureIDE. 


## Deriving Partial Feature Projects

Deriving Partial Feature Projects in FeatureIDE is very simple. 

1. Select the Configuration that you want to use to derive a Partial Feature Project and click it with the right mouse button.

2. In the context menu, select "FeatureIDE" -> "Derive Partial Feature Project with this Configuration".

![context_menu](https://user-images.githubusercontent.com/32126695/99548676-316f5300-29b9-11eb-9a03-4dcfab317878.png)

3. Wait for the derivation process to complete. A new project is created with the name of the configuration and a timestamp.

## What is a Partial Feature Project?
A Partial Feature Project is a subset of a Feature Project that is created with a partial configuration. This Partial Feature Project "locks in" all selections made in the configuration that is used to derive it and removes Features (and their corresponding assets) that were deselected. Thus, the set of products is a subset of the set of products of the original Feature Project. For more information, take a look at this [thesis about Subset Software Product Lines in FeatureIDE](https://github.com/PaulWestphal/FeatureIDE-subsetSPL/blob/develop/thesis.pdf).


## Implementing Derivation of Partial Feature Projects (for FeatureIDE developers)

Since the mapping between features in the feature model and code differs between composers, the derivation of Partial Feature Projects needs to be implemented by each composer separately. Currently this process is only supported by the composers [FeatureHouse](https://github.com/FeatureIDE/FeatureIDE/tree/develop/plugins/de.ovgu.featureide.core.featurehouse) and [Antenna](https://github.com/FeatureIDE/FeatureIDE/tree/develop/plugins/de.ovgu.featureide.core.antenna). To add this functionality to another composer, follow these steps:

1. The method `buildPartialFeatureProjectAssets()` from the Interface `IComposerExtensionClass` must be implemented in the composer class. This method has to removes all assets that are dead after deselected features are removed from the feature model.

2. To make the derivation process usable via the context menu, the new composer must be added to the `plugin.xml` file of the package `de.ovgu.featureide.ui`. Add another entry analogous to the other entries with the new composer id.

![addtocontextmenu](https://user-images.githubusercontent.com/32126695/99561096-e8260000-29c6-11eb-93d1-ac21ef4e437a.png)