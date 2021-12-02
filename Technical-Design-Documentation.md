# Technical Design Documentation 

This technical design documentation provides information on the architectural design decisions of the product. It will illustrate the components of the system and their relation with each other. Users of the software will gain an understanding of how the product works as well as understand the front- and backend architecture decisions.

<!-- SOFTWARE ARCHITECTURE -->
## Software Architecture

### Overview

-TODO: Introduction Text for our Software Architecture

### Architecture & Design Principles

<h4>Backend</h4>

<p>The Backend is built in a Microservice Architecture style with Spring Boot, which are listed as follows:
<ul>
<li>ProductArea Service (Handles the product areas. You can get listed all the product areas or create new product areas here) </li>
<li>ProductRating Service (Handles the ratings for products. You can create product ratings, update product ratings or find the rating for a specific product here.)</li>
<li>Product Service (Handles the products. You can for example create & delete products or update & find products by the ID here. )</li>
<li>Project Service (Handles the projects. You can create projects, find & update projects or get shown all projects here. )</li>
<li>Rating Service (Handles the ratings. You can get all ratings here or get a rating for a specific rating area.)</li>
<li>User Service (Handles the user management, like create or delete a user, finding a user or update the users email address and password)</li>
</ul>

</p>

<h4>Implementation</h4>

TODO: Auf die genaue Implementation eingehen

<h4>Frontend</h4>

TODO: 

Javascript 
CSS 
HTML

Framework -> React 


### Testing

TODO: Ausformulieren
Unit Tests (J-Unit)
Integration Tests
Automatisierung durch CI/CD?

### Software Architecture Diagrams

#### Runtime Components

![](https://github.com/amosproj/amos2021ws05-fin-prod-port-quick-check/blob/main/Documentation/Runtime%20Components%20New.PNG)


#### UML Diagram of Code Components

![](https://github.com/amosproj/amos2021ws05-fin-prod-port-quick-check/blob/main/Documentation/UML%20Diagram%20of%20Code%20Components.PNG)

### Technology Stack

In the following list you can see the projects underlying technology stack. It is a combination of the technologies, which we have used to build and run the application. To be more accurate it displays our used programming languages, front- and backend frameworks, software applications and our database decision.

1. **Programming Languages**
* _Java (Backend)_: Java is an object-oriented programming language which consists of a development tool for creating code and a runtime environment to run code.
* _JavaScript (Frontend)_: JavaScript is a scripting & just-in-time compiled programming language for web pages. It supports object orientation and is imperativ.
* _HTML (Frontend)_: HTML is a markup language for documents which can be displayed on web pages. It is used for structuring web pages and the content on the web page. 
* _CSS (Frontend)_: CSS is a style language which describes the presentation of a web site written in HTML. 

2. **Frameworks**
* _React (Frontend)_: Is an open-source frontend framework that is based on JavaScript. 
* _Spring Boot (Backend)_: Spring Boot is an open-source java framework used for a microservice architecture. 


3. **Version Control Software**
* _Git_: Git is a distributed version control system with the aim to help our group to develop the software together.
* _GitHub_: GitHub is the place where our repository lays. It is a provider for hosting software development and version control using Git.

4. **Database System**
* _HyperSQL_: Is a relational database system written in Java. 

5. **CI/CD-Tools**
* _GitHub Actions_: Is a continuous integration and continuous delivery platform, which automates building, testing and the development. 

6. **Other development tools**
* _Docker Engine_: Docker is for isolation of an application using containers. 
* _Docker CLI_: It is the Command Line Interace using Docker. 
 

