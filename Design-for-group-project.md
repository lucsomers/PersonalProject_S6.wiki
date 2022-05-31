For the group project, I contributed to the design of our application. It went through a few iterations before completion. Below are the different iterations we went through with the feedback we got to improve it.

***

In this iteration, we got the feedback that the arrows should not point both ways because there will be a request only from the services and not the other way around.
![MicroservicesCommunicationDiagram-microservices](https://user-images.githubusercontent.com/25814811/164187465-6250f02c-7fb9-467b-84ce-7b5b051f5463.jpg)

***

In this iteration, we removed the two-way arrows and started thinking about the usage of all services. The reason we removed the two-way arrow is because of the feedback we received last time.
![MicroservicesCommunicationDiagram-microservices (1)](https://user-images.githubusercontent.com/25814811/164187732-de9d6c43-7857-46bb-964f-3bf1c671f19c.jpg)

***

After thinking about it we decided to go without the authentication service because another group is making a service bus and they will be dealing with the authentication for the application. This way the user does not have to log in on all platforms. We also made the diagram look a bit more professional by changing the graphics to the current ones. The reason we chose to do the authentication within the API gateway is that this way it is easy to update and maintain the security and authentication within the application.

![MicroservicesCommunicationDiagram-microservices (2)](https://user-images.githubusercontent.com/25814811/164187950-7464fa67-e7ba-4e6a-a69e-879f7c66dc51.jpg)

***

After this, we decided on which programs to use for development. We started working with the indicated platforms below. 
![MicroservicesCommunicationDiagram-microservices (3)](https://user-images.githubusercontent.com/25814811/164188307-efe2661b-0138-4b59-a1c4-37e6c0acc9f6.jpg)

## Choices

React: We made the choice to work with react because in our team two people already know to react and this makes sure we can quickly create an application. 

Appsemble: The reason we picked Appsemble is that the promise of this program is to be easy to maintain without a lot of knowledge. Second, the framework already takes care of hosting and security for a big part. This will save time in the end even if we have to learn the low-code language. 

.net core: The reason we picked .net core is that I wanted to dive deeper into .net and keep learning new things in this language.

express js: We picked express because it is lightweight and easy to set up. Also, there was some knowledge about it in the group so it saves time to use this language for some parts of this semester.

Microservice architecture: The reason we chose a microservice architecture is that this way we can disconnect and connect services at will and also work more easily in our own preferred languages within the team. This makes sure we are able to deliver fast and work together in a way that suits the needs of the team.