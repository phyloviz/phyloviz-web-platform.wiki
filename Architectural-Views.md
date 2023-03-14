# Architectural Views

> In this section, we describe the architecture of the PHYLOViZ Web Platform. We describe the different components of the tool and how they interact with each other.

## Table of Contents

- [Phylogenetic Pipeline](#phylogenetic-pipeline)
- [Data Flow](#data-flow)
  - [Uploader Microservice](#uploader-microservice)
  - [Compute Microservice](#compute-microservice)
  - [Visualization Microservice](#visualization-microservice)
  - [Downloader Microservice](#downloader-microservice)

---

## Phylogenetic Pipeline

Phylogenetic analysis is a process that involves a series of steps. The PHYLOViZ Web Platform provides a set of components that implement each of these steps. The components are organized in a pipeline that processes the input data and produces the output data.

<div align="center">
  <img src="https://user-images.githubusercontent.com/74548852/224020584-747e6f11-d4fb-49e8-8359-e1c8d37e4c2a.png" alt= “Phylogenetic Pipeline” width="600">
</div>

As shown in the diagram above, phylogenetic analysis is composed of the following steps:

1. **Distance Matrix Computation** - The distance matrix is computed from the input data, which can be in form of profiles, fasta files, snp files, etc;
2. **Phylogenetic Inference** - The distance matrix is used to infer a phylogenetic tree;
3. **Visualization** - A visualization algorithm is applied to the phylogenetic tree to produce a visualization;
4. **Filters** - After the visualization is produced, the user can apply filters to the visualization to highlight specific features, add labels, etc;
5. **Report Generation** - The user can generate a report that contains the visualization and the filters applied to it.

---

## Data Flow

The following diagram shows the data flow between the different components of the PHYLOViZ Web Platform.

<div align="center">
  <img src="https://user-images.githubusercontent.com/74548852/224018979-17aa3d75-8c28-49f4-a71b-5874cf38209d.png" alt= “Data Flow” width="600">
</div>

As shown in the diagram above, the platform has several microservices that are responsible for different tasks. The microservices are organized in a pipeline that processes the input data and produces the output data. The pipeline is composed of the following microservices:

### Uploader Microservice

<div align="center">
  <img src="https://user-images.githubusercontent.com/74548852/224020120-9b4c2103-ed82-491c-88a4-b72f64b02f70.png" alt= “Uploader Microservice” width="600">
</div>

The Uploader Microservice is responsible for uploading the input data to the platform. The input data can be in form of profiles, fasta files, snp files, etc. The Uploader Microservice receives the input data from the user and stores it in the database. The Uploader Microservice also generates metadata that identifies this data. 

The database that stores the input data needs to be capable of storing large amounts of data, and so we need to use a scalable data storage solution, like the AWS S3 service. The metadata that identifies the input data can be stored in a non-relational database, like MongoDB.

### Compute Microservice

<div align="center">
  <img src="https://user-images.githubusercontent.com/74548852/224020172-6969294c-90da-448e-8062-ee1f76dc4f66.png" alt= “Compute Microservice” width="600">
</div>

The Compute Microservice is responsible for all the heavy computing and processing of data. The Compute Microservice receives the metadata that identifies the input data and uses it to retrieve the input data from the database. This microservice is responsible for computing processes like the distance matrix computation, phylogenetic inference and executing the optimization algorithms on a tree visualization.

This service uses a WMS (Workflow Management System) to manage the execution of the different workflows. This WMS can be implemented using the prototype [FLOWViZ](https://github.com/DIVA-IPL-Project/FLOWViZ), which uses the [Apache Airflow](https://airflow.apache.org/) framework, but this framework can be replaced by any other WMS in the future, if needed.

The WMS then communicates with multiple containerized tools, that execute the different steps of the phylogenetic pipeline. These tools can be existing prototypes, like [phyloDB](https://github.com/Brunovski/phyloDB), [phylolib](https://github.com/Luanab/phylolib), or they can be new tools that are developed specifically for this project.

### Visualization Microservice

<div align="center">
  <img src="https://user-images.githubusercontent.com/74548852/224019828-857ed3ba-60d0-4b64-b1dc-becff46c2de0.png" alt= “Visualization Microservice” width="600">
</div>

The Visualization Microservice is responsible for sending the visualization data of the phylogenetic tree to the user (coordinates) and applying the filters. Does not do any heavy computing, like optimization of the tree, that's the compute microservice's job.

Any data the user sends relevant to the visualization is sent through here, for example:
- The information of the drag of a particular node by the user, forcefully changing its coordinates. The visualization microservice receives this information and updates it in the database, in order for the compute microservice to see this change and compute from now on based on that. 

### Downloader Microservice

<div align="center">
  <img src="https://user-images.githubusercontent.com/74548852/224019632-3ed5b46e-cae6-4b18-a220-085c2eaffdb6.png" alt= “Downloader Microservice” width="600">
</div>

The Downloader Microservice is responsible for downloading the output data produced by the other microservices. The output data can be in form of a visualization, a report, etc. In the case of the profile dataset this may be the actual previously uploaded file.