# Overview
The object of the [Spigot](http://spigotmc.org/) buildpack is to make it easy to start a new code project for a plugin and launch it in a new Minecraft server. Since for many servers we will want to run more than one plugin at a time, we also need a mechanism to indicate that we want a set of plugins to be downloaded and installed when the server is launched.

Another feature of the buildpack will be to specify where to download the files for the world we want to host and where to save the world when the server shuts down.

Development tasks:
 1. Make an initial [buildpack](http://docs.cloudfoundry.org/buildpacks/custom.html) that starts a minecraft server.

The add the following features:
 2. Download a world for the server.
 3. Back-up the world when the server stops.
 4. Download and deploy an arbitrary set of plugins.
 5. Build and deploy a plugin from a code project.

# Project Notes
We will start by exploring other buildpacks that may serve as a good basis for the one we want to create:

_1. Has anyone else already created a Minecraft buildpack?_

> Yes. Github's mhsjlw [minecraft-buildpack](https://github.com/mhsjlw/minecraft-buildpack) project offers a strong start which includes support for saving to S3, though it lacks plugin support. The main issue we see is that it uses [ngrok](https://ngrok.com) and appears to require more open ports than Bluemix will allow.

Anyone else?
> An IBM [tutorial](https://www.ibm.com/developerworks/cloud/library/cl-bluemix-minecraft-watson-trs-4/) describes using Bluemix to host a Minecraft server and plugins using Docker containers. The Dockerfile used by the project provides some additional [guidance](https://github.com/kgb1001001/minecraft-project/blob/master/spigot/dockerfile). 

_2. Is the generic Java buildpack a good start?_

We may need this if we want the buildpack to help with compilation of the plugin, otherwise we may be able to live without this complexity.

_3. Are there other Java-based tools that would serve as a good starting point?_

Hopefully we won't have to look to closely here but if we get stuck, we may need to.

_4. Is the generic binary buildpack a good start?_

An option of last resort though this may be the simplest.

