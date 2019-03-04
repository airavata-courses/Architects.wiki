# Architecture diagram
![Architecture Diagram for 9to5IT](https://github.com/airavata-courses/Architects/blob/master/Architecture_Zookeeper.png)

# Main Goals

1. Implement CI/CD.
2. Implement service discovery for the micro services.

# Tasks Completed

1. Used Jenkins for CI/CD.
2. Implemented the service discovery feature using Zoo Keeper.
 
# Continuous Integration and Deployment

There are 5 instances running on jetstream using the openstack API. Jenkins is running on the instance at http://149.165.171.32:8080. There are 5 free style jobs catering to each Micro-service, and a main pipeline which builds all of the 5 services in a designated order. 

Each job includes steps to get the latest code from git, generate a docker image and run the container using the latest Docker image, and deploy to the remote instance where containers consisting of the micro-service runs. 
As soon as any changes are pushed to a microservice branch in Github, it's associated pipeline is triggered in Jenkins where it is build the docker image and run the container on the instance. This is how we achieve Continuous Integration and Deployment.

The 5 free style jobs in Jenkins are  namely Architects_Addprojects, Architects_UI, Architects_Usrmgmt, Architects_Search_filter and Architects_Apiserver. 
Along with the pipeline named Main Pipeline.
We will mail the credentials for Jenkins  if required. 

Further, any users can find the Docker image of the Latest code at : https://cloud.docker.com/repository/docker/dhanuman/architects2019

The docker image is named based on the latest commit, it is named in the format:
"ServiceName"_"LatestCommit"_2019

Any user can pull the docker image and run it in a docker environment to get the respective service running in a container with the latest code.

Application can be accessed at: http://149.165.170.200:3000



## 2. Zookeeper: Service Discovery
