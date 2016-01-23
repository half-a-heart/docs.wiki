# Current Plans

Jan 23, 2016

After initial experiments with Cloud Foundry buildpacks, we concluded that it would be easier to use Docker containers since entries in a Dockerfile are much easier to understand than buildpack code. (Examine the Java buildpack code for example.) We found the [MineOS](https://minecraft.codeemo.com) project and a [Dockerfile](https://github.com/yujiod/docker-mineos) which set up not only MineOS but also SSH so that we can login to the container remotely. Another discovery we made was that the author of MineOS has recently produced a [new version](https://github.com/hexparrot/mineos-node) of the control panel written for NodeJS instead of Python. This project has its own Dockerfile but does not have SSH built in. The new version of MineOS has built in support for Spigot so that we would be able to write and install our own plugins. So far we have been able to use BlueMix to launch the older python version of MineOS and to scp a world we built with the Redigers and had previously saved to the container where we configured it to work with a Minecraft server.

Next steps are as follows:

## Preserving Worlds (container storage will be unreliable)

We need to find an easy way to copy worlds off of the container and into more permanent storage since the containers can disappear at any time. One idea is to use the object storage service provided by BlueMix and to modify the NodeJS MineOS control panel to allow us to easily archive and restore worlds using the storage service. 

Since modifying the MineOS control panel will be the most time consuming part of this, an nice first step would be to get the the object storage service connected to the MineOS container and then have a cronjob that would periodically copy archives into the storage service and then back to the MineOS import directory so that if a container were ever lost, the worlds would still be available. This could be done via a simple script which becomes part of the Docker image and the cronjob could be installed in the Dockerfile itself or in a startup script. The next question is whether to start by forking the Docker project we have been using or the NodeJS control panel.

## Developing and Installing Plugins

We need to figure out how we want our development and deployment process to work when it comes to building custom plugins. One idea would be to push completed plugins to some kind of plugin storage repository and to modify the NodeJS MineOS control panel to allow us to select plugins from a the repository to download and install into a running Minecraft server. This seems like a good long term solution, though it will take some good coding time to accomplish. The quick and dirty approach--which will be a pain to maintain long term--would be to setup our development pipeline to deploy the plugins to the running container as a final step. While this will work nicely from the development perspective since there will be no extra steps to install the plugin, every time our target Minecraft server moves or gets a new IP address we will have to update our deployment process.

we will start by using [empty-spigot-plugin] (https://github.com/ReneHollander/empty-spigot-plugin)
we'll have to install [Gradle] (http://gradle.org/gradle-download/) 
# Historical Notes

Jan 3, 2016

Our initial plan is to create a Cloud Foundry [buildpack](http://docs.cloudfoundry.org/buildpacks/custom.html) which can be used to launch a Minecraft server using [Spigot](https://www.spigotmc.org) which allows for plugin authoring and to launch the buildpacks on [IBM Bluemix](http://bluemix.net/). To save worlds after a server has been shutdown we will push the files to some object storage service such Amazon S3 or object storage available as part of Bluemix. Plugin code will be stored in git either here at GitHub or with an IBM service that allows for online editing of code files in git. Bluemix also offers a pipeline service that will allow us to deploy plugins to a test instance and then promote them to production. All of this will take time to build since I have only after-school hours to work on it, but with the help of friends we'll get there eventually.