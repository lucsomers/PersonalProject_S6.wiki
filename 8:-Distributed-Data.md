Description
> You are aware of specific data requirements for enterprise systems. You apply best practices for distributed data during your whole development process, both for non-functional and functional requirements. You especially take legal and ethical issues into consideration.

## Contents
* [Group project designs](#Group-project-designs)
* [Containerizing](#containerizing)
* [General Data Protection Regulation](#general-data-protection-regulation)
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

## General Data Protection Regulation

GDPR for short. After looking into the rules for this I did find out that we are not saving any personal data according to [these rules](https://europa.eu/youreurope/business/dealing-with-customers/data-protection/data-protection-gdpr/index_en.htm#shortcut-2). Because we are not saving this kind of data and only receiving it from a different application this means we do not have to show a page in our application that would meet the transparent information guidelines that can be found [here](https://europa.eu/youreurope/business/dealing-with-customers/data-protection/data-protection-gdpr/index_en.htm#shortcut-9). Further information about when GDPR applies and not applies can be found [here](https://europa.eu/youreurope/business/dealing-with-customers/data-protection/data-protection-gdpr/index_en.htm#shortcut-0).

#### Contribution

This subject contributes to the learning outcome because it would have been illegal to save personal data without encryption. Also, it would be illegal to save personal data without telling the customer you are saving personal data. Because we looked into this ahead of time we could easily access how much time we needed to spend on implementing the GDPR rules.

***

## Reflection
I would rate myself Proficient in this learning outcome because the way we made the whole application work is made so that every microservice is self-contained. It has its own database and is not dependent on any service. Because the microservices are self-contained they are able to be disconnected and connected at will. 
