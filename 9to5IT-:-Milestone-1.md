# Description
A Portal for freelancers and Organizations to meet. The users of the Portal can view the projects available, the freelancers who have signed up and also search for the projects or people for their choice!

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
- Pip : https://pip.pypa.io/en/stable/installing/


# Steps to clone the Repository:
Clone The Repo: https://github.com/airavata-courses/Architects 
> git clone https://github.com/airavata-courses/Architects

Change directory to Architects/
> cd Architects/

Checkout branch to Development
> git checkout Development

# Step 1: Set up Search and filter

> Open a new terminal window

Change directory to search-filter/
> cd search-filter/

Install python package virtualenv
> pip install virtualenv

Additional installation for Windows:
> pip install virtualenvwrapper-win

Create searchfilter-env Environment for linux and mac :- 
> python3 -m venv searchfilter-env

Create searchfilter-env Environment for Windows :- 
> mkvirtualenv searchfilter-env

Start python virtual environment :- 
For Linux and MAC:
> source searchfilter-env/bin/activate


install python requirements.txt
> pip install -r requirements.txt

run Python file
> python index.py


# Step 2: Set up api-server

> Open a new terminal window

Change directory to api-server/
> cd api-server/

Install NPM dependencies
> npm install

Start Node server
> npm start


# Step 3: Set up usr-module

> Open a new terminal window

Change directory to usr-module/
> cd usr-module/

Install NPM dependencies
> npm install

Start Node server
> npm start


# Step 4: Setup project-module

> Open a new terminal window

Change directory to project-module/
> cd project-module/

Run the Maven command to create the jar file
> mvn package

Execute the Application jar file in target folder.
> java -jar target/9to5IT-0.0.1-SNAPSHOT.jar


# Step 5: Start the UI client.

> Open a new terminal window

Change directory to usr-module/
> cd ui-module

Install NPM dependencies
> npm install

Start the React Applicatiom
> npm start

Client side:

URL: http://localhost:3000/


# Contact:

Harish Maruthi : hmaruthi@iu.edu

Adithya HS : hsadi@iu.edu

Deepak Hanumanthaiah : dhanuman@iu.edu








