> Besides functionality, you develop the architecture of enterprise software based on quality attributes. You especially consider attributes most relevant to enterprise contexts with high volume data and events. You design your architecture with future adaptation in mind. Your development environment supports this by being able to independently deploy and monitor the running parts of your application.

***
## Contents
* [Proof of concept projects](#proof-of-concept-projects)
* [Designs for group project](#Design-for-group-project)
* [Scalability within the project](#Scalability-within-the-project)
* [Reflection on choices in the project](#reflection-on-choices-in-the-project)
* [Reflection](#reflection)

***

## Proof of concept projects
For this learning outcome, I started making some proof of concept test applications. The first one was an empty one, after this, I got feedback from Jean-Paul to make my project with a template this actually made it clearer for me and easier to set up a project. 

[CICD POC project](https://github.com/lucsomers/S6_GitHubActionPOC)

_Started with this:_  
![image](https://user-images.githubusercontent.com/25814811/160077098-f7a4ffba-22fb-43dd-a411-87210459d7a7.png)

_Got the feedback to use this:_  
![image](https://user-images.githubusercontent.com/25814811/160077229-62cd9105-0e9e-4c08-b077-095c105b4219.png)

#### Contribution

The CICD pipeline is used to automatically publish all applications to cloud-based platforms. These deployments will handle load-balancing and are contained in a Kubernetes cluster so they can update with minimal downtime.

***

## Design for group project
For the group project, I helped a lot with making and talking about the design of our application. On the following page, there is a description of what I did and how the process went while developing the designs.

[Designs](Design-for-group-project)

#### Contribution

By designing the microservice architecture the way it is now we can always scale bigger or smaller with minimal effort. We can remove and add microservices to the API gateway and because of the independence of all of the existing microservices non will break.

***

## Scalability within the project

The project is designed in a way that every microservice is self-contained. This means that one microservice will not be dependent on another. This makes sure that if one service is in need of a bigger database or more process power we are able to upscale every service individually depending on usage and needs. We could scale in width because multiple services can be connected to the gateway indefinitely, also we are able to scale in height by upgrading a system with better equipment to handle more requests or to save more data.

#### Contribution

This subject contributes to the learning outcome because within the designs of the project we kept in mind that the application must be able to scale up and down according to the needs of a customer. The application should be able to be used by different companies of different sizes and with different needs. For dinner in motion, it is important to be able to scale because the company could expand to different locations or become bigger because of expansion in a different branch like they are doing now with their museum exhibition with light.

***

## Reflection on choices in the project

Within the project, we chose a microservice architecture because we wanted to be able to adapt to dinner in motion and integrate with their current systems in place already. With the whole class, we looked at the current systems in place at the company and came to the following conclusion (See picture below).

![image](https://user-images.githubusercontent.com/25814811/171657135-0ec0f1c3-85cf-4a72-9590-a8c5d3861694.png)

The picture above is the real microservice architecture the company needs. Looking back at the current system design of our project I do think it would have been a better choice to keep to the microservice architecture according to the picture above and then build our system as part of the bigger picture in a monolithic way to keep things more organized and also to make sure the product was a more cohesive application. However, the way we did work now made sure everybody could work in a more comfortable zone because the language in which everyone could write was connected to all different services. I do think this made for faster delivery of functional products.

***

## Reflection

I would rate myself Proficient in this learning outcome because I successfully deployed one of our microservices with the use of an automated process and also contributed a lot to the overall design of the project. I did that both a monolithic and microservice approach are valuable to a design and that a combination of both would have worked better in the project we made.