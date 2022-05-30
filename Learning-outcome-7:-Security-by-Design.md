Description
> You investigate how to minimize security risks for your application, and you incorporate best practices in your whole software development process.

***

## Contents

* [Kubernetes](#kubernetes)
* [Security by design](#security-by-design)
* [Reflection](#reflection)

***

## Kubernetes

For this subject, I started with the setup of a Kubernetes cluster. When I am able to deploy this cluster there will be built-in security because our microservices cannot be accessed from outside the cluster. The API gateway will handle external calls and we are able to focus our authentication on the gateway only so it is centralized and easy to maintain.

I first created the tutorial below to start after trying this again I did find an alternative.
[Kubernetis_Workshop_Tutorial.pdf](https://github.com/lucsomers/PersonalProject_S6/files/8561284/Kubernetis_Workshop_Tutorial.pdf)

The alternative I found was Minikube and with this, I set up a cluster without any problems.

#### Contribution
This subject contributes to this learning outcome because it will make sure that our microservices are protected by the API gateway.

***

## Security by design

When designing our application, I made sure that every service is only accessible through the API gateway. Here will be an authentication step that makes sure the request is coming from the API gateway when going to a microservice.

#### Contribution

This subject contributes to the learning outcome because the security of the application can be managed in one place. This makes it easy to maintain and update the authentication of the application.

***

## Reflection
I would rate myself Orienting in this learning outcome because I still need to look into authentication and security within the API gateway. I want to search for more info on the subject of securing the API gateway and I also want to look into how to work with tokens for use in our 
