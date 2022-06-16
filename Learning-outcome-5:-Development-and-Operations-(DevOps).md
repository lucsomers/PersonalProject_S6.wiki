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

#### Why

Before I started using GitHub actions we were using something else. I picked up GitHub actions because we were already working in GitHub and this made sure we kept everything in one place. I did look into different options before picking this one. I looked into the following:

* **Excel:** Very good program but not to keep everything connected and to work with multiple people. Also, Excel has its uses but not really this one.
* **Jira:** I did have a bit of experience with Jira but after looking into this more I think it will take too much time to fully implement this and understand it because Jira has a lot of functionality and our small team with a small-time window does not have the time to learn this.
* **Github projects:** After looking into this I started using the non-beta variant. This was not good and did not meet what I expected from a program like this. It was too hard to keep track of everything in one place and it did not work fast enough.
* **Github projects beta:** After seeing that there was a beta of the old Github actions I looked into it. This did work I could make views for all the tasks that we needed and I also could keep the different tasks on different boards and show these in place of a presentation and all of this was done in 1 hour. This also was an environment where we already worked so this gave even more reason to use it.
* **Trello:** I looked into Trello and discussed this with the group. I used it for multiple projects now but for the size of our group, it is not feasible. Trello does not give us the free amount of content different programs give us and it does not have the easy overviews like GitHub actions. It is however very fast to set up and I do like this more when I am with a smaller group and smaller project.

#### Contribution

This subject contributes to the learning outcome because it is the first step in understanding how to use and set up a CI/CD pipeline.

***


## Azure deployment

Within this subject, I started with the creation of an azure service through Fontys. I then created a server to start deploying to. After this, I created an image and pushed it to the docker hub. I need to figure out how to connect this image to my Azure server and then I will be done with hosting. I did make an automated push to azure services through their pipeline. This will happen when I push changes to the master branch.

After looking into this more I did get the project running on the server. Now every time I push to my [release/azureliveserver](https://github.com/After-Dark-Communications/Q1-2022-email-service/tree/release/azureliveserver) it will build and push a docker image to the docker hub and after this, the azure server will pull this image and deploying it. For a description of the steps look [here](deployment-of-email-service)

***

## Reflection

For this learning outcome, I rate myself Proficient because after setting up a good CI/CD pipeline and making rules about how to work within the project I can see the value in this pipeline and it makes working together on a project very fast and clean. Because the development can be pushed live quickly I can easily give demos with a working product whenever I need it.