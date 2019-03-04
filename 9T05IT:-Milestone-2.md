# Architecture diagram
![Architecture Diagram for 9to5IT](https://github.com/airavata-courses/Architects/blob/master/Architecture_Zookeeper.png)

### Design Details:

* Git Branches: There are 5 feature branches for each of the 5 microservices in the system. [UI(react)](https://github.com/airavata-courses/Architects/tree/user_interface) , [API routing gateway and Authentication server](https://github.com/airavata-courses/Architects/tree/api-srvr), [search/find service (python)](https://github.com/airavata-courses/Architects/tree/search_filter), [project management (Java Spring)](https://github.com/airavata-courses/Architects/tree/add_projects), [User management (node)](https://github.com/airavata-courses/Architects/tree/usr-mgmt).

[APPLICATION USE CASES](https://github.com/airavata-courses/Architects/wiki/User-Stories)

* Jenkins: is configured to pull the code for each commit into any of these code repos and build those services for each of the commits on them. There is a pipeline job which builds and brings up all the services.

* Zookeeper: Zookeeper should be up and running before all the build at a given host. Service discovery. All the services upon startup register themselves with zookeeper.

* There are 5 different Virtual Machines on the jetstream which we have used to build and deploy our services using jenkins.

VMs: 
project module: ubuntu@149.165.169.58
api module: ubuntu@149.165.168.94
ui module: ubuntu@149.165.170.200
search module: ubuntu@149.165.169.54
user module: ubuntu@149.165.157.205 

* Dockers are used to containerize and have sandbox for each services with required dependency on the above VMs.

* API server queries the zookeeper server for each request and forwards it to the designated backend service and returns the response to UI service. API server is also responsible for authorizing requests which is useful in exposing the API for external world.

# Main Goals

1. Implement CI/CD.
2. Implement service discovery for the micro services.

# Tasks Completed

1. Used Jenkins for CI/CD.
2. Implemented the service discovery feature using Zoo Keeper.
 
# Continuous Integration and Deployment

There are 5 instances running on jetstream using the OpenStack API. Jenkins is running on the instance at http://149.165.171.32:8080. There are 5 freestyle jobs catering to each Micro-service and the main pipeline which builds all of the 5 services in a designated order. 

Each job includes steps to get the latest code from git, generate a docker image and run the container using the latest Docker image, and deploy to the remote instance where containers consisting of the micro-service runs. 
As soon as any changes are pushed to a microservice branch in Github, it's associated pipeline is triggered in Jenkins where it is building the docker image and run the container on the instance. This is how we achieve Continuous Integration and Deployment.

The 5 freestyle jobs in Jenkins are namely [Architects_Addprojects](https://github.com/airavata-courses/Architects/wiki/Jenkins:-Add-Projects), Architects_UI, Architects_Usrmgmt, Architects_Search_filter and Architects_Apiserver. 
Along with the pipeline named Main Pipeline.
We will mail the credentials for Jenkins if required. 

Further, any users can find the Docker image of the Latest code at: https://cloud.docker.com/repository/docker/dhanuman/architects2019

The docker image is named based on the latest commit, it is named in the format:
"ServiceName"_"LatestCommit"_2019

Any user can pull the docker image and run it in a docker environment to get the respective service running in a container with the latest code.

The application can be accessed at http://149.165.170.200:3000



## 2. Zookeeper: Service Discovery

# What is a zookeeper?
ZooKeeper is a distributed coordination service to manage a large set of hosts. Co-ordinating and managing a service in a distributed environment is a complicated process. ZooKeeper solves this issue with its simple architecture and API.

# How is Zookeeper implemented in 9to5IT?
A server(leader) runs in a separate instance and the services --addProjects, apiServer, userInterface, userManagement and searchFilter all follow the leader. Every service registers to the server with its public IP and port number and for every registration on the server side, a Znode is created with its public IP and port number. Each service sends heartbeat to the server for every 5000 milliseconds letting the server know of its existence. On every request from the UI, the API server queries zookeeper to check the existence of a particular Znode. If the API server finds the Znode it takes the data from the Znode and forwards requests to that particular service. If a service is down, it fails to send the heartbeat to the server and hence the Znode will be deleted.  

For more understanding on zookeeper please refer to the below links
https://www.tutorialspoint.com/zookeeper/zookeeper_api.htm
https://zookeeper.apache.org/

# Improvements from the last milestone:

* Continuous Integration and Continuous Deployment using Jenkins.
Helps us make sure about the commits if they are safe and stable to the application.

* Removal of Installation Documents and Overhead using DOCKER.
Dockerizing the system dependency with the application has made it easy for continuous integration and deployment as well.

* Service Discovery using Zookeeper.
We removed a lot of dependency in code about the hosts for deploying the services. Initially, these were hardcoded to specific hosts. Now all the services use zookeeper to know about the address of service.