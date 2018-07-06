![](https://github.com/sarahckohl/assignforce-client/raw/staging/src/assets/revature_logo_250.png)
# Assignforce Microservice Architecture
The microservices within our application are split up into twelve parts. We have utilized Zuul, Eureka, Spring Cloud Config, and RabbitMQ to help create a versatile microservice architecture. The other services we have implemented provides basic CRUD functionality to our Assignforce client.

## Gateway Service
For our gateway service, we are leveraging Netflix's open source Zuul. Utilizing routes, we have created a filter for each incoming request to be mapped to its respective data service.

## Discovery Service
Our registry of service utilizes Eureka to manage load balancing among our services.

## Configuration Service
The configuration of each microservice is done through a separate service. For this, we are extending a Spring Cloud Config project to provide this configuration.

## Messaging Queue
We are leveraging Rabbit MQ for a message broker. To allow for greater extendibility of Assignforce, and to allow for the accommodation of large throughput of requests, we have implemented a message broker.

## Data Services
There are services for each object being tracked: **Batches**, **Curriculum**, **Location**, **Trainer**, **User**, **Availability**, **Skill**. Each of these contains basic CRUD functionality. The format of the respective objects is defined in the [[RESTful API]].
