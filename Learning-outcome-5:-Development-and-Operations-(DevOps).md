Description
> You set up environments and tools which support your chosen software development process. You provide governance for all stakeholders’ goals. You aim for as much automation as possible, to enable short release times and high software quality.

***

## Contents

* [Docker and Kubernetes](#Docker-and-Kubernetes)
* [Way of working](#way-of-working)
* [Github actions](#Github-actions)
* [Azure deployment](#azure-deployment)

***

## Docker and Kubernetes
For this learning outcome, I started looking into docker and Kubernetes. This was needed to start the deployment of our application to the web.

[Docker and Kubernetes](Docker-and-Kubernetes)

#### Contribution

This subject contributes to the learning outcome because through docker I am able to host my docker containers and I am able to pull these from a different place like azure.

## Way of working

Within the project, we used different rules to keep our workflow clean. When someone works on a feature he does so by creating a feature/branch_name branch. This branch is coming from the development branch. From the development branch, there will be created a release/branch_name branch. This branch will act as the activator for the deployment to the cloud service of choice. Before something gets merged to the dev branch there will be automatic testing this way the dev branch is a stable branch but in development. This is to make sure that everyone that works on a feature always has a working clean start. When there is a push to the release branch acceptance test will be run. This version gets delivered to the customer and if he gives the approval there will be a commit made to the release production branch which is the live version available to the public.

#### Contribution

This subject contributes to the learning goal because our way of working and how it is set up will make sure we have a smooth workflow in which we always try to be clean. The double-checking in the end by keeping development en production separate makes sure the acceptance tests are completed successfully and the customer likes the changes before going live.

***

## Github actions
To set up the CI/CD pipeline I chose Github actions. With this, I wanted to make sure to know how this could be implemented. That is why I chose to look into the subject further. More info about this can be found by following the link below.

[Github actions](Github-actions)

#### Choice

When looking into CI/CD I viewed a few pipeline programs before making the choice for GitHub actions. I needed a program that would teach me what a ci/cd pipeline was and also something that was free to use the whole semester. Here are my findings:

* **CircleCi:** When looking into circle ci I thought it was very easy to set up and use the program. But this wouldn't let me learn the more basics of ci/cd this is why I did not go for this option in the backend. It is used in our front-end to set up and deploys there and I do like to use it for further projects when possible but for now, I want to learn how a pipeline works and I do think that that is better done with something else.
* **Jenkins:** After looking into Jenkins I saw that there was a lot of documentation and I did work with it in my internship but I did not set it up there. After talking with the group they said they tried to set up Jenkins multiple times but it was not that easy to grasp so that threw me off. I do like to look into this in the future because working with a full setup was very nice during my internship.
* **Github actions:** Because we were already working on GitHub for the project overview and coding I naturally was drawn to GitHub actions. After looking into it a bit I started doing some research. I did come to the conclusion that using this would learn me the basics and also it got used in the same environment as the rest of the project. This made it so I chose to use this one.

#### Contribution

This subject contributes to the learning outcome because it is the first step in understanding how to use and set up a CI/CD pipeline.

***


## Azure deployment

Within this subject, I started with the creation of an azure service through Fontys. I then created a server to start deploying to. After this, I created an image and pushed it to the docker hub. I need to figure out how to connect this image to my Azure server and then I will be done with hosting. I did make an automated push to azure services through their pipeline. This will happen when I push changes to the master branch.

After looking into this more I did get the project running on the server. Now every time I push to my [release/azureliveserver](https://github.com/After-Dark-Communications/Q1-2022-email-service/tree/release/azureliveserver) it will build and push a docker image to the docker hub and after this, the azure server will pull this image and deploying it. For a description of the steps look [here](deployment-of-email-service)

***

## Reflection

For this learning outcome, I rate myself Proficient because after setting up a good CI/CD pipeline and making rules about how to work within the project I can see the value in this pipeline and it makes working together on a project very fast and clean. Because the development can be pushed live quickly I can easily give demos with a working product whenever I need it.