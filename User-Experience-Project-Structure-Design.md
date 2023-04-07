# User Experience Project Structure Design

> In this section, we describe the user experience project structure design of the PHYLOViZ Web Platform. We describe the vision of what the user will be able to do within the app's project structure and what features are to be available.

## Table of Contents

- [Creating a Project](#creating-a-project)
- [Uploading Files](#uploading-files)
- [Creating a Dataset](#creating-a-dataset)
- [Computing and Visualizing](#computing-and-visualizing)
  - [Dataset](#dataset)
  - [Distance Matrix](#distance-matrix)
  - [Tree](#tree)
  - [Tree View](#tree-view)
  - [Files](#files)
- [Multiple Views and Algorithms](#multiple-views-and-algorithms)
- [What's new - Main differences from PHYLOViZ ONLINE and PHYLOViZ (desktop version)](#whats-new---main-differences-from-phyloviz-online-and-phyloviz-desktop-version)

## Creating a Project

Firstly, the user must create a project, giving it a name.
Withing the project, they can upload files separately and create datasets.

An empty project file structure is shown to the user, containing no uploaded files and no datasets.

<div align="center">
  <img src="https://user-images.githubusercontent.com/12070060/230628732-28901daf-17c8-4500-bc35-96ee84b06eb7.png" alt= “” width="400">
</div>

## Uploading Files

The user can opt to first upload the files, and only after that create a dataset selecting these pre-uploaded files.
The files will remain in the project, not associated directly with a single dataset. This allows for these files to be used in multiple datasets.

The files fall under two categories: Typing Data and Isolate Data, and on the moment of the upload, the correct type of the file must be chosen to be associated with the file.

<div align="center">
  <img src="https://user-images.githubusercontent.com/12070060/230629660-8fd8fe80-47f6-440b-94da-bfed1dd14def.png" alt= “” width="400">
</div>

## Creating a Dataset

To create a dataset, which will hold all the resources of a certain study, a typing data must be selected to be associated with the dataset. The dataset has one and only one typing data. An isolate data file can optionally also be selected (again, only one).

This selection of data can be through the pre-uploaded files ([shown here](#uploading-files)), or through uploading directly in the dataset creation.

Notice below that the isolate data and typing data are linked.

<div align="center">
  <img src="https://user-images.githubusercontent.com/12070060/230631504-580eedbe-6a30-4ad2-85e0-8b5b07c9ed6e.png" alt= “” width="400">
</div>

## Computing and Visualizing

### Dataset

Clicking on the dataset will show a list of options:
- **Launch Tree** - Launches a tree view, choosing an already existent tree or computing a new one and showing the tree view at the end.
- **Compute Distance Matrix** - Computes a distance matrix.
- **Compute Tree** - Computes a tree, choosing from an existent distance matrix or computing a new one.
- **View Typing Data** - View the typing data as a table.
- **View Isolate Data** - View the isolate data as a table.

When choosing the compute distance matrix, compute tree or launch tree options, the project file structure will update as shown in the below images.

<div align="center" vertical-align="top">
  <img src="https://user-images.githubusercontent.com/12070060/230637536-d2ec68ca-c3d5-4aa3-a150-c598ecc02dc9.png" alt= “” width="400">
  <img src="https://user-images.githubusercontent.com/12070060/230637588-baaf6d32-68fb-4da3-82b9-1a44eff81c6b.png" alt= “” width="400">
  <img src="https://user-images.githubusercontent.com/12070060/230637626-914977c9-1534-449b-b77f-7a5006eb36cc.png" alt= “” width="400">
</div>


Just like the dataset, clicking in any of the resources will show a list of options:

### Distance Matrix
- **View** - View the distance matrix. Multiple view options may be available (table view, heatmap view).
- **Compute tree** - Computes a tree, which is the next step.
- **Launch tree** - Go through the rest of the computational steps (calculate inference tree, calculate coordinates) and show the tree at the end.
- **Download** - Download the distance matrix as a file.

### Tree
- **View** - View the tree. Multiple view options may be available.
- **Launch tree** - Compute and show a tree view.
- **Download** - Download the tree as a file.

### Tree View
- **View** - View the tree view (in the specified layout, with filters, etc).

### Files
Clicking a file (typing or isolate data) shows options too:
- **View** - View the data in a table.
- **Download** - Download the file.

## Multiple Views and Algorithms
Whenever an option that computes a tree view is selected, a new Tree View is created, possibilitating multiple views even if the same tree was used. Notice in the image below that there is only one existing tree, but multiple views.

<div align="center">
  <img src="https://user-images.githubusercontent.com/12070060/230640802-48083caa-1ca7-407c-a644-ea00d5486816.png" alt= “” width="400">
</div>

Each resource is identified with a source specifying how it was loaded into the dataset; might be by computation/algorithm or by direct upload e.g. newick file. Also, provided the option to choose what algorithm is to be used for each step, this may result in multiple algorithms being used, and being appropriately organized in the project structure.

<div align="center">
  <img src="https://user-images.githubusercontent.com/12070060/230641742-ea7530c8-fad7-40c6-8e2a-4e8782e5f3e0.png" alt= “” width="400">
</div>

# What's new - Main differences from PHYLOViZ ONLINE and PHYLOViZ (desktop version)

In the online version, it's already possible to view the distance matrix as a heatmap, but the limitation is that it's necessary to compute all the steps and launch the tree, and only after that the possibility of generating a heatmap based on selected nodes is given. In this new version, the aim is to provide an easy way to compute and visualize only what the user deems as necessary.

In the desktop version, it's already possible to to generate multiple tree views for a same project. However, these views encompass all the intermediate steps. In this new version, it is important for the intermediate steps to be shown and carefully organized, providing a way for multiple algorithms to be used in different combinations.