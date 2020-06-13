# Why do you need docker? 
Makes compatibility issues between different OSs a thing of the past. You can run each component of an app in a separate container (environment). 

# Containers
An isolated process running on your computer. Completely isolated environment that all share the same OS kernel. LXC containers (low level infrastructure made easily with high level software). Because LXC is so low level, Docker needs privileged access to your kernel to build these containers.  A container has all the code and its dependencies so the application runs reliably. 

Each container does one thing, and does that one thing well. 

Containers can talk to each other using networking - if the containers are on the same network they can talk to each other. 

# VM's vs Containers 
Containers are lightweight and can boot up quickly. They are an abstraction at the app layer that packages code and dependancies together. Multiple containers can run on the same machine and can handle multiple applications. 

Virtual Machines are really big and are measured in GBs. They can also be slow to boot. 

A Docker image is a template, or a private file system just for your container. It provides all the file and code your container needs to run. 

When you run a container based on the docker image that you build, the application is launched by using private resources which are securely isolated from your computer.  

You can share these images to Docker Hub to allow other users to easily download and run the image on their machines. 

#Getting Started
###Community Edition - FREE
###Enterprise Edition - NOT FREE

## Installing on a mac - install a linux VM or **Docker Desktop for Mac**. (I'm installing the desktop version for mac) 
https://www.docker.com/get-started

<img width="536" alt="Screen Shot 2020-06-13 at 5 46 18 PM" src="https://user-images.githubusercontent.com/54979804/84574363-def09180-ad9d-11ea-92ef-18d1c8752215.png">

#Dockerfile 
In order to build an app you need to make a Dockerfile which is a text based script of instructions that creates the container image. The Dockerfile will have no extensions. 

#Container Volumes 
These are used to persist the data from one container to the next. "Volumes provide the ability to connect specific filesystem paths of the container back to the host machine". "By creating a volume and attaching (often called "mounting") it to the directory the data is stored in, we can persist the data."