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
A Partial Feature Project is a subset of a Feature Project that is created with a partial configuration. This Partial Feature Project "locks in" all selections made in the configuration that is used to derive it and removes Features (and their corresponding assets) that were deselected. Thus, the set of products is a subset of the set of products of the original Feature Project.
