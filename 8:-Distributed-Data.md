Description
> You are aware of specific data requirements for enterprise systems. You apply best practices for distributed data during your whole development process, both for non-functional and functional requirements. You especially take legal and ethical issues into consideration.

## Contents
* [Group project designs](#Group-project-designs)
* [Containerizing](#containerizing)
* [Reflection](#reflection)

***

## Group project designs
For the group project, we made designs that define how we build the services that we need to create an enterprise system. The results can be found on the following page:
[Group project design page](Design-for-group-project)

#### Contribution
This subject contributes to the learning outcome because the design is the way the application is built and thinking about a scalable architecture before starting is important, especially when working with a group.

***

## Containerizing
For this subject I containerized one of the microservices to be a deployable microservice. It can be run on any machine and will install mongoDB automatically on the first run.

* [API gateway project](https://github.com/After-Dark-Communications/Q1-2022-APIGateway)
* [survey api](https://github.com/After-Dark-Communications/Q1-2022-Express-Survey-Service)

By downloading the projects above you can run the docker-compose of the API gateway and this will make sure the applications get to run together in 2 containers.

#### Contribution
Because the microservices are independent they have only a connection to their own database. This way the application is scalable to infinity. The databases can be hosted for every application on their own in a place that does not matter for the overall application to work.

***

## Reflection
I would rate myself Proficient in this learning outcome because the way we made the whole application work is made so that every microservice is self-contained. It has its own database and is not dependent on any service. Because the microservices are self-contained they are able to be disconnected and connected at will. 
