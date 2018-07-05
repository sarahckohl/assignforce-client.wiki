Assignforce can be broken down into two parts. The Assignforce client, an angular application that allows users to send requests to the API Gateway. The Micro-Service architecture for managing the 

## [[Assignforce Client]]
The Assignforce client is an angular application that is transpiled into HTML, JavaScript and CSS. It allows us to modularize our code and utilize the strict typing of Typescript.

## [[RESTful API]]
REST is a style of architecture that focuses on being client server independent. To this end, we have defined the format of the data being exchanged.

## [[Security Architecture]]

## [[Microservice Architecture]]
The microservices within our application are split up into twelve parts. We have utilized Zuul, Eureka, Spring Cloud Config, and RabbitMQ to help create a versatile microservice architecture. The other services we have implemented provides basic CRUD functionality to our Assignforce client.