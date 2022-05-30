> Besides functionality, you develop the architecture of enterprise software based on quality attributes. You especially consider attributes most relevant to enterprise contexts with high volume data and events. You design your architecture with future adaptation in mind. Your development environment supports this by being able to independently deploy and monitor the running parts of your application.

***
## Contents
* [Proof of concept projects](#proof-of-concept-projects)
* [Designs for group project](#Design-for-group-project)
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

## Reflection

I would rate myself Proficient in this learning outcome because I successfully deployed one of our microservices with the use of an automated process and also contributed a lot to the overall design within the project. 