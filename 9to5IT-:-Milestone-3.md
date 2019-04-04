## Task accomplished in this milestone

* Docker Containers
* Kubernetes Master-Slave integration
* Load Testing using JMeter

### Docker Containers

Please refer to Milestone 2. Since we had dockerized our services during Milestone 2.

## Improvements from Milestone 2 :

* Used Kubernetes to make the system more available.

## Jenkins server Details:

Our jenkins server is running on http://149.165.171.32:8080/

> Peer reviewers, please use below mentioned credentials:

 username: ci-admin

 password: admin

Our website is hosted on http://149.165.170.200:3000/

## Kubernetes

### How 9to5it is architectured using kubernetes

![](https://github.com/airavata-courses/Architects/blob/master/resources/milestone3/kubernetes.PNG)

### Details
Each of our micro-services is deployed as pod(s). Pods are grouped by the type of microservice and a kubernetes service is created for each type. This service is exposed to the ingress api server through internal ports. The ingress api server of kubernetes is exposed to the outside world through an external port and it redirects traffic to all our web services.


[JMeter Load testing](https://github.com/airavata-courses/Architects/wiki/3.b-Jmeter-Test)
