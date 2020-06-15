https://www.youtube.com/watch?v=fqMOX6JJhGo - An incredibly insightful tutorial 
# Why do you need docker? 
Makes compatibility issues between different OSs a thing of the past. You can run each component of an app in a separate container (environment). 

# Containers
An isolated process running on your computer. Completely isolated environment that all share the same OS kernel. LXC containers (low level infrastructure made easily with high level software). Because LXC is so low level, Docker needs privileged access to your kernel to build these containers.  A container has all the code and its dependencies so the application runs reliably. 

Each container does one thing, and does that one thing well. 

Containers can talk to each other using networking - if the containers are on the same network they can talk to each other. 

Each container has its own unique IP address, which means you can find it in the network by using the command 'dig' with the network alias of the container (like if the container was called 'app', using 'dig app' would return that container's IP. 
Containers only live as long as the process inside it, so if the web server crashes, the container stops.

Containers are not meant to run an OS, just instances of applications, processes, databases etc.     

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

# Dockerfile 
In order to build an app you need to make a Dockerfile which is a text based script of instructions that creates the container image. The Dockerfile will have no extensions. 
Dockerfiles are written in an Instruction - argument framework. So on the left side of the document in all caps is the instruction followed by what you want to pass to that instruction. Example: RUN pip install flask. All dockerflies must start with a FROM instruction that specifies a base OS or another image. (FROM ubuntu)  

# Container Volumes 
These are used to persist the data from one container to the next. "Volumes provide the ability to connect specific filesystem paths of the container back to the host machine". "By creating a volume and attaching (often called "mounting") it to the directory the data is stored in, we can persist the data."
Otherwise, when you delete a container, all the data that has been created in that instance will be deleted!! 
* **Docker volume create volume_data** this command creates a file called volume_data. You can then mount this file to a location inside a container where the data is stored, followed by the image name. (docker run -v data_volume:/var/lib/mysql mysql)  

# Docker Compose 
This is a tool to define and share multi-container applications. So if you have one container for a database, one for an app, etc, you can display them all together. 
Docker Compose is automatically downloaded with the Docker Desktop! 
It creates a .yml file 
# Docker Networks 
Three networks are first installed with the initial download of docker bridge, host, and none. Bridge is the default network that all newly created containers connect to. **Docker network ls** will list all the networks 
**Docker inspect container-name** will also reveal the IP/MAC address and network information of a specific container. Each time you start a container a new IP address will be created. 
# Can you use Docker with Django?? 

* Yes! Long story short is that these two tools are very easy to use together. 
* In the Django environment in terminal, do the command 'touch Dockerfile' to create the file with the instructions that makes the container image. Open up the Dockerfile to edit it, and type in any instructions needed. 
* Once that is done you can create the image using the 'Docker build' command. 
* You can define what port to listen on etc ('docker run -it -p 80:8888 name-of-image') 

https://www.youtube.com/watch?v=KaSJMDo-aPs - basic video explaining django and docker 
https://www.codingforentrepreneurs.com/blog/django-on-docker-a-simple-introduction - blog post on how to do this

# Deploying with Docker
https://medium.com/@habibridho/docker-as-deployment-tools-5a6de294a5ff
Use docker compose to link all of the containers together. 

You can use something called "Docker Swarm" in addition to docker compose to deploy the app! There are other technologies available to help with this too.  

<img width="895" alt="Screen Shot 2020-06-14 at 2 42 21 PM" src="https://user-images.githubusercontent.com/54979804/84594952-49acd600-ae4d-11ea-8253-973c2f66c6bc.png">


# Some commands 
* **docker ps**  This will list all of the running containers 
* **docker ps -a** This will list all of the containers, both running and stopped. 
* **docker stop container-name** This will stop a specific container from running, which allows it to then be removed. 
* **docker rm container-name** will remove the container permanently. 
* **docker rmi image** removes the image, but all containers using the image must be stopped and deleted. 
* **docker run image** this will run a container with the image process inside it 
* **docker run -d image** this will run the container in the background mode (-d = detached) 
* **docker attach container-id-or-name** this will bring the container back to the front 
* **docker pull image-name** this will pull an image 
* **docker run -name container-name-you-want image-name** This will name a container and put the image you choose inside it
* **docker run -it** runs the container in an interactive mode, -i, but also allows for it to show terminal outputs, -t.
* **docker inspect container-name** This will show the specs for a given container 
