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

We have developed three micro-services:
* User management - We have made use of Node.js for this micro-service. It will take the users details entered in the registration form and store in the database. It will also fetch data from the database the user to be displayed on the home page. If the user has to add a project , he has to login using his email id and password.

* Add Project - This micro-service is built in Java SpringBoot. This feature ensures that the user can add projects once he is logged in. The added project will be displayed in the home page as soon as the user enters the respective details of the project and clicks on add project.

* Search - The Search micro-service has been developed using Flask. The user can search for both projects as well as people by using this micro service.

The front end of the application is implemented in React.

# Steps to start the application :
