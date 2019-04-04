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

Kubernetes URL: https://149.165.171.39:31098



Token: eyJhbGciOiJSUzI1NiIsImtpZCI6IiJ9.eyJpc3MiOiJrdWJlcm5ldGVzL3NlcnZpY2VhY2NvdW50Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9uYW1lc3BhY2UiOiJkZWZhdWx0Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9zZWNyZXQubmFtZSI6ImRhc2hib2FyZC10b2tlbi1yZmtudiIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VydmljZS1hY2NvdW50Lm5hbWUiOiJkYXNoYm9hcmQiLCJrdWJlcm5ldGVzLmlvL3NlcnZpY2VhY2NvdW50L3NlcnZpY2UtYWNjb3VudC51aWQiOiIyNWQyNzUwNi01NjQxLTExZTktOWJmYy1mYTE2M2U2NTY0NTAiLCJzdWIiOiJzeXN0ZW06c2VydmljZWFjY291bnQ6ZGVmYXVsdDpkYXNoYm9hcmQifQ.YmfIVaUrJb1Kqet8XW53bOtPRhycx_aCkurKApq0HsNRiUgrrFtTxsDtGWn4CWhfDVFoR1HHDtAauP-uQM43z9OL7rTvHCY9OxK0AbJImywb7i9rr3zCCV2l7AXWFxKFMvCJnIJqRZAaw6pAJk-Lp23zcy4dFcR4T0KLBN5loahd6M9btrE70MTuMKMT3a4SoSip2nOMpa8vA-gwwQXmiQeSLeLG3udhvjnVpKlzoN9t7vpVsdbNMzErSKdc-zH_v048Z93h_nU3uDXzd4zWa52qkxqMZn60uKGA3j-fQH9O0JD51onlfq71papNN2CdOOiLdjdhSuG91yqSipPA0w

[JMeter Load testing](https://github.com/airavata-courses/Architects/wiki/3.b-Jmeter-Test)
