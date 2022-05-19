Description
> You are aware of specific data requirements for enterprise systems. You apply best practices for distributed data during your whole development process, both for non-functional and functional requirements. You especially take legal and ethical issues into consideration.

__add a choice subject to all headers where you explain what you looked at and why you chose what you chose. also why you did not pick up the other ones__

__What do I do next time __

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
I would rate myself a beginner in this subject because I understand the means of the distributed data and I now made one containerized application with it but I need to implement it to fully understand the way of working.
