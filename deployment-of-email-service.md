When I started working on the deployment of the email service I first looked into setting up my azure development environment.

![image](https://user-images.githubusercontent.com/25814811/170212345-9129a2b7-d3db-4ea4-800d-26e94d02a06e.png)

***

After setting up the app service I looked into all the options in the sidebar to see which one I needed to set up the CI/CD for the project. This seems to be the _implementatiecentrum_ page.

![image](https://user-images.githubusercontent.com/25814811/170212839-acdcf2fd-763b-4346-b28a-25d5fb75ea7b.png)

***

When I got there I connected my GitHub account to Azure and then selected and requested access to the group project. 

![image](https://user-images.githubusercontent.com/25814811/170213067-c923837a-de5c-4a5b-9f2c-76223710a2eb.png)

***

Now every time I push to the release/azureliveserver branch the following will happen.

* GitHub actions pushes an image to docker hub.
* GitHub actions tells azure that there is an update
* Azure downloads and deploys the latest image from the docker hub.

The docker file for this can be found [here](https://github.com/After-Dark-Communications/Q1-2022-email-service/blob/release/azureliveserver/.github/workflows/master_emailservicegroup2.yml)

![image](https://user-images.githubusercontent.com/25814811/170213922-c9c5b311-d128-4378-ad9a-57835fc30113.png)

![image](https://user-images.githubusercontent.com/25814811/170215128-dc87b240-f1ab-4738-bf41-9b5374afa247.png)

![image](https://user-images.githubusercontent.com/25814811/170215271-a9f73630-960d-41c5-9637-9928b1825450.png)

***

## Learning points

When this was all done I started working on the docker file. Because of some problems with the nested folder structure of the project, it took longer than expected but I learned that when working with nested folders the docker file will need adaptation to compensate for it.

There is also an bug with the swagger page not being accesable through the app service I am still looking into this.
