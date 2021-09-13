**Docker** | **Scripts** | **Persistance**
***
The idea of using [Docker](https://docs.docker.com/language/nodejs/run-containers/) as a deployment tool came naturally when we decided about hosting a Minecraft server. Docker has been around for enough time to have substantial documentation and support online and as for minecraft even longer. <br>
Deploying a docker container can be as straightforward as running `docker run <image>` <br>
However automating an entire setup requires more configuration. For this purpose we use [Docker-Compose](https://docs.docker.com/compose/) that allows us to configure many containers in one go. <br>
Here we are setting the details of two services that will run in their own containers:
![Services](https://imgur.com/a/7mFcwYK)