## Architecture and Design details.
[Refer This Page](https://github.com/airavata-courses/Architects/wiki/9to5IT-:-Milestone-3#kubernetes)

## Task Accomplished
* Google OAuth Login.
* Load balancing using haproxy
* Blue - Green Deployment spread across IU and TACC. 
* CI/CD for Blue - Green Deployment using Jenkins.

## Authenticating using open id connect
Authentication is implemented in 9to5it using Google OAuth. Users can use their google accounts to login to our website.

The link to access our application is http://js-171-205.jetstream-cloud.org:30008/

## Load balancing using haproxy
Haproxy is used to implement load balancing across multiple clouds. Haproxy checks the availability of the application on a particular cloud and redirects the traffic to production if it is in working state or redirects the traffic to backup if the production fails. The configuration for haproxy is located at /etc/harproxy/haproxy.cfg.  

## Relative Improvements
* Increased Robustness- Fault tolerance by spanning deployments across multiple networks.
* Increased Scalability from highly available multiple replicas and improved Load Balancing by HAProxy.
* Password Management made easy using Google OAuth.
* Elegant and User-friendly UI.

## Challenges Faced
* MongoDB connection from Kubernetes on ubuntu VMs with the default Docker.
* Fix, converted VMs to CentOS and installed Docker.
* Handling tokens with google auth.
* Deploying kubernetes configuration files through jenkins.


