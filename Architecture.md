# Architecture

The following diagram shows the system's main components and their interactions. The system is composed of a backend application (server-side) and a frontend application (client-side). 

![image](https://user-images.githubusercontent.com/74548852/233808942-0e88cade-6ddf-4dbd-a4c3-22435c9b6bcb.png)

The [backend](https://github.com/bodybuilders-team/phyloviz-web-platform/wiki/backend) is composed of a set of microservices, which are responsible for the execution of the algorithms and the storage of the data. 

The [frontend](https://github.com/bodybuilders-team/phyloviz-web-platform/wiki/frontend) is composed of a web application, which is responsible for the visualization of the data and the interaction with the user. The frontend application communicates with the backend application through a REST API, which is provided by the API Gateway.