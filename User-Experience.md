# User Experience
* [Computing and Visualizing](#computing-and-visualizing)
* [Multiple Views and Algorithms](#multiple-views-and-algorithms)
* [What's new - Main differences from PHYLOViZ ONLINE and PHYLOViZ (desktop version)](#whats-new---main-differences-from-phyloviz-online-and-phyloviz-desktop-version)

Firstly, the user must create a project, give it a name, and upload the necessary files, like the profiles dataset.

A project file structure is shown to the user, first only having the initial uploaded files (profiles dataset).

<div align="center">
<img src="https://user-images.githubusercontent.com/12070060/223167209-5fc1af1f-bf92-4863-a6b4-28a20255b57e.png" alt= “” width="400">
</div>


## Computing and Visualizing
### Profiles Dataset
Clicking on the dataset box will show a list of options:
* **Launch Tree** - Go through all the computational steps (calculate distance matrix, calculate inference tree, calculate coordinates) and show the graph tree at the end.
* **Calculate Distance Matrix** - Calculates the distance matrix, which is the next step.
* **View** - View the dataset as a table.

When choosing the launch tree or calculate distance tree options, the project file structure will update as shown in the below images.

<div align="center">
<img src="https://user-images.githubusercontent.com/12070060/223157824-49a513fb-9a32-4739-8aea-fd554ef4073e.png" alt= “” width="400">
<img src="https://user-images.githubusercontent.com/12070060/223158016-71d14198-8881-4231-9e95-461f5b5102df.png" alt= “” width="400">
</div>

Just like the dataset box, clicking in any of the intermediate step boxes will show a list of options:

### Distance Matrix
* **View** - View the distance matrix. Multiple view options may be available (table view, heatmap view).
* **Calculate inference tree** - Calculates the inference tree, which is the next step.
* **Launch tree** - Go through the rest of the computational steps (calculate inference tree, calculate coordinates) and show the graph tree at the end.

### Inference Tree
* **View** - View the inference tree. Multiple view options may be available.
* **Calculate tree coordinates** - Calculates the tree coordinates, which is the next step.
* **Launch tree** - Go through the rest of the computational steps (calculate coordinates) and show the graph tree at the end.

### Tree Coordinates
* **View** - View the tree coordinates. Multiple view options may be available (graph tree).

## Multiple Views and Algorithms
Whenever an option that calculates the tree coordinates is selected (this includes the launch tree options), a new Tree Coordinates box is created, possibly resulting in multiple views, even if the same algorithms were used.

<div align="center">
<img src="https://user-images.githubusercontent.com/12070060/223167679-540ef14e-17e2-4953-9742-2f62414c0d71.png" alt= “” width="400">
</div>

Each step is identified with the specific algorithm that was used. Provided the option to choose what algorithm is to be used for each step, this may result in multiple algorithms being used, and being appropriately organized in the project structure.

<div align="center">
<img src="https://user-images.githubusercontent.com/12070060/223170675-8320f903-f624-4c2a-a1ad-b17a9659f5f3.png" alt= “” width="400">
</div>

# What's new - Main differences from PHYLOViZ ONLINE and PHYLOViZ (desktop version)

In the online version, it's already possible to view the distance matrix as a heatmap, but the limitation is that it's necessary to compute all the steps and launch the tree, and only after that the possibility of generating a heatmap based on selected nodes is given. In this new version, the aim is to provide an easy way to compute and visualize only what the user deems as necessary.

In the desktop version, it's already possible to to generate multiple tree views for a same project. However, these views encompass all the intermediate steps. In this new version, it is important for the intermediate steps to be shown and carefully organized, providing a way for multiple algorithms to be used in different combinations.