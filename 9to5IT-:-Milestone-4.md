## Architecture and Design details.
[Refer This Page](https://github.com/airavata-courses/Architects/wiki/9to5IT-:-Milestone-3#kubernetes)

## Task Accomplished
* Google OAuth Login.
* Blue - Green Deployment spread across IU and TACC using HAProxy. 
* CI/CD for Blue - Green Deployment using Jenkins.

## Relative Improvements
* Increased Robustness- Fault tolerance by spanning deployments across multiple networks.
* Increased Scalability from highly available multiple replicas and improved Load Balancing by HAProxy.
* Traffic control from version management from Blue Green deployment.
* Password Management made easy using Google OAuth.
* Elegant and User friendly UI.

## Challenges Faced
* MongoDB connection from Kubernetes on ubuntu VMs with the default Docker.
* * Fix, converted VMs to CentOS and installed Docker.
* 

