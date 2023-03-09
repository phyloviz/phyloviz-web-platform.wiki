# Architectural Views

> In this section, we describe the architecture of the PHYLOViZ Web Platform. We describe the different components of the tool and how they interact with each other.

The PHYLOViZ Web Platform is a modular web-based tool for phylogenetic analysis. It is composed of a set of components that interact with each other to provide the user with a complete phylogenetic analysis experience.

## Table of Contents

- [Architectural Views](#architectural-views)
  - [Table of Contents](#table-of-contents)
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
<img src="https://user-images.githubusercontent.com/74548852/224015994-2d673db8-e006-428c-ae68-98404a2821bc.png" alt= “Phylogenetic Pipeline” width="600">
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
<img src="https://user-images.githubusercontent.com/74548852/224016974-fc1b898e-b686-4aae-b05d-88a1c331462a.png" alt= “Data Flow” width="600">
</div>

As shown in the diagram above, the platform has several microservices that are responsible for different tasks. The microservices are organized in a pipeline that processes the input data and produces the output data. The pipeline is composed of the following microservices:

### Uploader Microservice

<div align="center">
<img src="https://user-images.githubusercontent.com/74548852/224017570-e84c961b-576b-4a87-a6a7-a2269bda9106.png" alt= “Uploader Microservice” width="600">
</div>

The Uploader Microservice is responsible for uploading the input data to the platform. The input data can be in form of profiles, fasta files, snp files, etc. The Uploader Microservice receives the input data from the user and stores it in the database. The Uploader Microservice also generates metadata that identifies this data. 

The database that stores the input data needs to be capable of storing large amounts of data, and so we need to use a scalable data storage solution, like the AWS S3 service. The metadata that identifies the input data can be stored in a non-relational database, like MongoDB.

### Compute Microservice

<div align="center">
<img src="https://user-images.githubusercontent.com/74548852/224017645-e23a9d24-a992-4a84-96ce-c5c267ff740b.png" alt= “Compute Microservice” width="600">
</div>

The Compute Microservice is responsible for processing the data uploaded by the Uploader Microservice. The Compute Microservice receives the metadata that identifies the input data and uses it to retrieve the input data from the database. This microservice is responsible for computing processes like the distance matrix computation and the phylogenetic inference.

This service uses a WMS (Workflow Management System) to manage the execution of the different workflows. This WMS can be implemented using the prototype [FLOWViZ](https://github.com/DIVA-IPL-Project/FLOWViZ), which uses the [Apache Airflow](https://airflow.apache.org/) framework, but this framework can be replaced by any other WMS in the future, if needed.

The WMS then communicates with multiple containerized tools, that execute the different steps of the phylogenetic pipeline. These tools can be existing prototypes, like [phyloDB](https://github.com/Brunovski/phyloDB), [phylolib](https://github.com/Luanab/phylolib), or they can be new tools that are developed specifically for this project.

### Visualization Microservice

<div align="center">
<img src="https://user-images.githubusercontent.com/74548852/224017370-562513bf-8bba-417b-8497-19d7a6e52073.png" alt= “Visualization Microservice” width="600">
</div>

...

### Downloader Microservice

<div align="center">
<img src="https://user-images.githubusercontent.com/74548852/224017325-17ef6a2f-6c4c-452c-94dc-b2bf67013a76.png" alt= “Downloader Microservice” width="600">
</div>

...