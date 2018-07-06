![](https://github.com/sarahckohl/assignforce-client/raw/staging/src/assets/revature_logo_250.png)
# Assignforce Architecture
An outline of the architecture of Assignforce and its web services in order facilitate the on boarding of new developers. The Assignforce can be broken up into three parts: the web client, the microservice API, and the data exchange format.

## [[Assignforce Client]]
The Assignforce client is an angular application that is transpiled into HTML, JavaScript and CSS. It allows us to modularize our code and utilize the strict typing of Typescript.

## [[RESTful API]]
REST is a style of architecture that focuses on being client server independent. To this end, we have defined the format of the data being exchanged.

## [[Security Architecture]]
Assignforce achieves both authentication and authorization by utilizing Auth0 with Java Web Tokens (JWTs). This simplifies the security portion of the workflow in the back-end by delegating these tasks, along with user management, to a third-party service.

## [[Microservice Architecture]]
The microservices within our application are split up into twelve parts. We have utilized Zuul, Eureka, Spring Cloud Config, and RabbitMQ to help create a versatile microservice architecture. The other services we have implemented provides basic CRUD functionality to our Assignforce client.