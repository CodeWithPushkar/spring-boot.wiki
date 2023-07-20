# Spring Boot Overview
Spring Boot is a Java framework that makes it easier to create and run Java applications.
Spring Boot is an open-source Java framework used to create a Micro Service. 
Spring boot is developed by Pivotal Team, and it provides a faster way to set up, configure, and run both simple and web-based applications. It is a combination of Spring Framework and Embedded Servers. 
The main goal of Spring Boot is to reduce development, unit test, and integration test time and in Spring Boot, there is no requirement for XML configuration.
It simplifies the configuration and setup process, allowing developers to focus more on writing code for their applications.
Spring Boot, a module of the Spring framework, facilitates Rapid Application Development (RAD) capabilities.

### # Introduction to Spring Boot
Spring is widely used for creating scalable applications. For web applications Spring provides
Spring MVC which is a widely used module of spring which is used to create scalable web applications.
But main disadvantage of spring projects is that configuration is really time-consuming and can be a bit overwhelming for the new developers. Making the application production-ready takes some time if you are new to the spring.
Solution to this is Spring Boot. Spring Boot is built on the top of the spring and contains all the features of spring. And is becoming favourite of developer’s these days because of it’s a rapid production-ready environment which enables the developers to directly focus on the logic instead of struggling with the configuration and set up.

### **Features of Spring Boot**
1. Spring Boot is built on the top of the conventional spring framework. So, it provides all the features of spring and is yet easier to use than spring.
2. It allows to avoid heavy configuration of XML which is present in spring
Unlike the Spring MVC Project, in spring boot everything is auto-configured. We just need to use proper configuration for utilizing a particular functionality.
For example: If we want to use hibernate(ORM) then we can just add @Table annotation above model/entity class(discussed later) and add @Column annotation to map it to table and columns in the database
3. It provides easy maintenance and creation of REST end points:
Creating a [REST API](https://www.geeksforgeeks.org/rest-api-introduction/) is very easy in Spring Boot. Just the annotation @RestController and @RequestMapping(/endPoint) over the controller class does the work.
4. It includes embedded Tomcat-server:
Unlike Spring MVC project where we have to manually add and install the tomcat server, Spring Boot comes with an embedded Tomcat server so that the applications can be hosted on it.
5. Deployment is very easy, war and jar file can be easily deployed in the tomcat server:
war or jar files can be directly deployed on the Tomcat Server and Spring Boot provides the facility to convert our project into war or jar files. Also, the instance of Tomcat can be run on the cloud as well.
6. Microservice Based Architecture:
Microservice, as the name suggests is the name given to a module/service which focuses on a single type of feature, exposing an API(application peripheral interface).
7. Provide production-ready features like health checks, and externalized configuration.

### # Spring Boot flow architecture

Layers in Spring Boot: There are four main layers in Spring Boot:
1. Presentation Layer: As the name suggests, it consists of views(i.e. frontend part)
2. Data Access Layer: CRUD (create, retrieve, update, delete) operations on the database comes under this category.
3. Service Layer: This consist of service classes and uses services provided by data access layers.
4. Integration Layer: It consists of web different web services(any service available over the internet and uses [XML] messaging system).

Client <http request> Controller <> Service layer                           <Database (JPA / SpringData)> Model
                                    [Dependency Injection]
                                    Repository class extending CRUD services

### ### Road map to learn Spring-boot  
1. Learn Java Programming
2. Spring Framework
Core:
* Bean Life Cycle
* Dependency Injection
* Inversion of Control
* Bean Factory and Application Context
Web:
* Annotations
* MVC Structure
* Configuration
* Integrating different libraries/frameworks (Like Hibernate)
* Profiles
AOP (Aspect Oriented Programming):
* How AOP Works
* Creating PointCut, JoinPoint, Aspect, etc (Basics Only)
3. Spring Security
* Authentication
* Authorization
* OAuth2
* Form Authentications
* JWT(JSON Web Token)
4. Spring-boot
* Importance of Spring Boot
* Auto Configuration and Adding Configuration
* Properties/YAML
* Integration with other libraries/frameworks
* REST API (HTTP Methods and HTTP Status Codes)
5. Databases
SQL:
* MySQL
* PostgreSQL
* Oracle
NoSQL:
* MongoDB
* Cassandra
Spring Data
* Spring Data JPA
* Spring Data MongoDB
* Spring Data JDBC

6. Microservices
Spring Cloud
* Spring Cloud Gateway
* Spring Cloud Config
* Spring Cloud Circuit Breaker
* Spring Cloud OpenFeign
* Spring Cloud Sleuth
Microservices Patterns (Basics Understanding)
* Aggregator
* CQRS
* SAGA
* Event Sourcing
DevOps (Will be plus)
* Docker
* Kubernetes
* Cloud
   AWS
   GCP
   Azure

