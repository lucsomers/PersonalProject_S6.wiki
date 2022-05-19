Description
> You can explain what a cloud platform provider is and can deploy (parts of) your application to a cloud platform. You integrate cloud services (for example Serverless computing, cloud storage, container management) into your enterprise application, and can explain the added value of these cloud services for your application.

***

## Contents

* [Deployment through CICD](#deployment-through-CICD)
* [Looking into cloud services](#cloud-services)
* [Deployment to azure](#azure-deployment)
* [Reflection](#reflection)

***

## Deployment through CICD

For this learning outcome, I am working on automatically deploying through our CICD pipeline. I did make a proof of concept that is very basic and started implementing the things I found out there in our group project.

[CICD proof of concept](cicd-poc)

### Contribution

This subject contributes to the learning outcome because I think it is important to learn how to automate the whole process until deployment to the cloud. The setup of the CICD pipeline in this proof of concept is only a starter to understanding how to even set up the environment for future use.

***

## Cloud services

Before starting I have been looking into different cloud services. My findings can be seen [here](looking-into-cloudservices).

### Contribution

this subject contributes to the learning outcome because before deploying to a cloud service it is important to know what a cloud service is and what it can do. Also because there are so many cloud service providers I needed to make a good choice for what cloud service I will use.

***

## Azure deployment

Within this subject, I started with the creation of an azure service through Fontys. I then created a server to start deploying to. After this, I created an image and pushed it to the docker hub. I need to figure out how to connect this image to my Azure server and then I will be done with hosting. I did make an automated push to azure services through their pipeline. This will happen when I push changes to the master branch.


After looking into this more I did get the project running on the server. Now every time I push to my [release/azureliveserver](https://github.com/After-Dark-Communications/Q1-2022-email-service/tree/release/azureliveserver) it will build and push a docker image to the docker hub and after this, the azure server will pull this image and deploying it. For a description of the steps look [here](deployment-of-email-service)

### Contribution

This subject contributes to the learning outcome because I learned how to deploy an email service to the cloud and make this automated.

***

## Reflection

I would rate myself proficient in this learning outcome because I now fully understand how to deploy a project to the cloud and automate the process for this. After doing this hands-on I do think I would like to deploy a service to a different cloud service to see how it works there. The connection part was the part I looked up to but quickly found out that it was not hard to connect the existing pipeline to the deployment in azure.
