# User Experience Project Structure Design

> In this section, we describe the user experience project structure design of the PHYLOViZ Web Platform. We describe the vision of what the user will be able to do within the app's project structure and what features are to be available.

## Table of Contents

- [Creating a Project](#creating-a-project)
- [Computing and Visualizing](#computing-and-visualizing)
  - [Profiles Dataset](#profiles-dataset)
  - [Distance Matrix](#distance-matrix)
  - [Inference Tree](#inference-tree)
  - [Tree View](#tree-view)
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

### 

Clicking on the dataset will show a list of options:
- **Launch Tree** - Launches a tree view, choosing an already existent tree or computing a new one and showing the tree view at the end.
- **Compute Distance Matrix** - Computes a distance matrix.
- **Compute Tree** - Computes a tree, choosing from an existent distance matrix or computing a new one.
- **View Typing Data** - View the typing data as a table.
- **View Isolate Data** - View the isolate data as a table.
- **Download** - Download the dataset as a file.

When choosing the launch tree or calculate distance tree options, the project file structure will update as shown in the below images.

<div style="display: flex; align-items: center;">
  <img src="https://user-images.githubusercontent.com/12070060/230635131-87dbfe9e-a333-4a20-bf9f-298de93bb9e6.png" alt= “” width="400" style="vertical-align: top;">
  <img src="https://user-images.githubusercontent.com/12070060/230635359-84d57887-7a3f-472c-82d3-62c23af9b72c.png" alt= “” width="400" style="vertical-align: top;">
  <img src="https://user-images.githubusercontent.com/12070060/230635518-db512112-3427-4362-b121-1d39cadb4860.png" alt= “” width="400" style="vertical-align: top;">
</div>

Just like the dataset box, clicking in any of the intermediate step boxes will show a list of options:

### Distance Matrix
- **View** - View the distance matrix. Multiple view options may be available (table view, heatmap view).
- **Calculate inference tree** - Calculates the inference tree, which is the next step.
- **Launch tree** - Go through the rest of the computational steps (calculate inference tree, calculate coordinates) and show the tree at the end.
- **Download** - Download the distance matrix as a file.

### Inference Tree
- **View** - View the inference tree. Multiple view options may be available.
- **Calculate tree coordinates** - Calculates the tree coordinates, which is the next step.
- **Launch tree** - Go through the rest of the computational steps (calculate coordinates) and show the graph tree at the end.
- **Download** - Download the inference tree as a file.

### Tree View
- **View** - View the tree. Multiple view options and layouts may be available.

## Multiple Views and Algorithms
Whenever an option that calculates the tree coordinates is selected (this includes the launch tree options), a new Tree View box is created, possibly resulting in multiple views, even if the same algorithms were used.

<div align="center">
  <img src="https://user-images.githubusercontent.com/12070060/224327704-d1913315-92f7-419f-83ce-3ff08de7bae3.png" alt= “” width="400">
</div>

Each step is identified with the specific algorithm that was used. Provided the option to choose what algorithm is to be used for each step, this may result in multiple algorithms being used, and being appropriately organized in the project structure.

<div align="center">
  <img src="https://user-images.githubusercontent.com/12070060/224327625-c35ead89-f5cc-479c-8721-832801a75cc1.png" alt= “” width="400">
</div>

# What's new - Main differences from PHYLOViZ ONLINE and PHYLOViZ (desktop version)

In the online version, it's already possible to view the distance matrix as a heatmap, but the limitation is that it's necessary to compute all the steps and launch the tree, and only after that the possibility of generating a heatmap based on selected nodes is given. In this new version, the aim is to provide an easy way to compute and visualize only what the user deems as necessary.

In the desktop version, it's already possible to to generate multiple tree views for a same project. However, these views encompass all the intermediate steps. In this new version, it is important for the intermediate steps to be shown and carefully organized, providing a way for multiple algorithms to be used in different combinations.