# Description
A Portal for free Lancers and Organizations to meet. The users of the Portal can view the projects available, the free lancers who have signed up and also search for the projects or people for their choice!

# Technologies
* Microservices: 
    1. Flask 
    2. NodeJS
    3. Java Springboot

* DB - MongoDB
* Front end - React 

# User Stories
* Allow users to register with our portal
* Users must be able to view the available projects and the free lancers that have signed up to the portal
* Able to search for the projects or people of their choice.

# Napkin diagram
![Napkin Diagram for 9to5IT](https://github.com/airavata-courses/Architects/blob/master/Napkin_Diagram.png)

# Architecture diagram
![Architecture Diagram for 9to5IT](https://github.com/airavata-courses/Architects/blob/master/Architecture.png)

# Microservices

We have developed four micro-services:
* User management - We have made use of Node.js for this micro-service. It will take the users details entered in the registration form and store in the database. It will also fetch data from the database the user to be displayed on the home page. If the user has to add a project , he has to login using his email id and password.

* Add Project - This micro-service is built in Java SpringBoot. This feature ensures that the user can add projects once he is logged in. The added project will be displayed in the home page as soon as the user enters the respective details of the project and clicks on add project.

* Search - The Search micro-service has been developed using Flask. The user can search for both projects as well as people by using this micro service.

* Central API Routing Server - This service is responsible for authenticating the requests which may have originate from any source. Allows the requests which need no authentication(Guest User). API routing is the second main task of the service. It knows about all other services, maintains a registry and routes the client request to the respective services. This has to be deployed on a reliable and robust infrastructure due to its cost of failure. There has to be multiple instances of API routing services which receive requests in a round robin fashion. We can implement a Service discovery wrapper on top of this service which dynamically discovers the services and registers them. It should check the status of each of the services and plan the task delegation.

The front end of the application is implemented in React.

# Pre-requisite :
- Python 3.7 : https://www.python.org/downloads/release/python-370/
- Java SE JDK 1.8 : https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
- Node v11.6.0 : https://www.npmjs.com/get-npm
- Maven : http://ftp.wayne.edu/apache/maven/maven-3/3.6.0/binaries/apache-maven-3.6.0-bin.zip


# Steps to start the application :
Clone The Repo: https://github.com/airavata-courses/Architects 
> git clone https://github.com/airavata-courses/Architects

Change directory to Architects/
> cd Architects/

Checkout branch to development
> git checkout development

* To be continued
