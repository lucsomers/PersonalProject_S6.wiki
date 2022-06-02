Description
> You set up environments and tools which support your chosen software development process. You provide governance for all stakeholders’ goals. You aim for as much automation as possible, to enable short release times and high software quality.

***

## Contents

* [Docker and Kubernetes](#Docker-and-Kubernetes)
* [Github actions](#Github-actions)
* [Azure deployment](#azure-deployment)

***

## Docker and Kubernetes
For this learning outcome, I started looking into docker and Kubernetes. This was needed to start the deployment of our application to the web.

[Docker and Kubernetes](Docker-and-Kubernetes)

#### Contribution

This subject contributes to the learning outcome because through docker I am able to host my docker containers and I am able to pull these from a different place like azure.

***

## Github actions
To set up the CI/CD pipeline I chose Github actions. With this, I wanted to make sure to know how this could be implemented. That is why I chose to look into the subject further. More info about this can be found by following the link below.

[Github actions](Github-actions)

#### Contribution

This subject contributes to the learning outcome because it is the first step in understanding how to use and set up a CI/CD pipeline.


***


## Azure deployment

Within this subject, I started with the creation of an azure service through Fontys. I then created a server to start deploying to. After this, I created an image and pushed it to the docker hub. I need to figure out how to connect this image to my Azure server and then I will be done with hosting. I did make an automated push to azure services through their pipeline. This will happen when I push changes to the master branch.

After looking into this more I did get the project running on the server. Now every time I push to my [release/azureliveserver](https://github.com/After-Dark-Communications/Q1-2022-email-service/tree/release/azureliveserver) it will build and push a docker image to the docker hub and after this, the azure server will pull this image and deploying it. For a description of the steps look [here](deployment-of-email-service)

***

## Reflection

For this learning outcome, I rate myself a beginner. I do understand the main usage of CI/CD and I do see the added value for a project this will bring. I need to look into this subject further and make sure to automatically deploy a created package to an external server before fully understanding how to use the CI/CD to its full potential.