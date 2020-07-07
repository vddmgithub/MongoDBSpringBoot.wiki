Install docker for Mac
https://hub.docker.com/editions/community/docker-ce-desktop-mac/

Once Docker shows up running 
![Docker Version Command](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/MongoVersionCheck.png)

Now docker is installed on the Mac. 
And lets run helloworld. Since Hello-World is not there its image is pulled and then we can run the instance.

## Docker HelloWorld
![](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/HelloWorld.png)

### Explanation
The above picture shows HelloWorld is not image is not there,  then docker pulls the image from Docker Hub and runs it.

Now lets check what images are there 
![](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/DockerImagesCommand.png)

## About Docker
![How Docker Works](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/How%20Docker%20Works.png)

## Docker Flow
![](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/DockerFlow.png)

## Getting Started on Mongo using Docker
Pull the Mongo Images from DockerHub
![](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/DockerPullMongo.png)

### Docker Pull command on Command Prompt
![](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/DockerPullMongoTerminal.png)

### Docker Images (now this should list Mongo too)
![](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/DockerCommands1.png)

### As of now no container are running...
![](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/NoAppRunning.png)

## Kick Start Docker Mongo
![DockerMongoStart](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/DockerStartCommand.png)

You can see on the Docker For Mac App that one container is running as shown below
![](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/MongoContainerRunning.png)

## Connecting via Java Code
Following steps needs to be followed
1. Kills the container
2. Restart with Port forwarding
3. Using the above port need to connect via Java program

### Step 1 : Kill Mongo Container
Control + C --- would kill the process that runs the container as well.
![](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/ListOfRunningContainers.png)

### Restarting running instance with Port Forwarding
Command: docker run -p 27017:27017 mongo

### Java Program
Use the exposed port in application.
![ApplicationYmlWithPort](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/ApplicationYamlWithPort.png)

**Spotting this Application Logs**
![](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/ApplicationStartLogs.png)

### Seeing the documents getting persisted in MongoCompass
![MongoCompass](https://github.com/vddmgithub/MongoDBSpringBoot/blob/master/images/MongoCompass.png)

# Code is available here
https://github.com/vddmgithub/MongoDBSpringBoot/tree/master/src 
