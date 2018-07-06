![](https://github.com/sarahckohl/assignforce-client/raw/staging/src/assets/revature_logo_250.png)
# Assignforce Client
The Assignforce web client is written in Angular and manages its modules into sub folders.

## environments
The typescript files in the environments folder only export a single object each. This object contains all of the environment variables required to run the program for each build. There are 4 different environments: local server, production, production in memory database, and default.

## assets
The assets folder contains images and icons required for the normal operations of the web client. This includes Revature branding as well as interface icons.

## components
A component in Angular is a bundle of Html, CSS, and TypeScript that represents an element on the web page. Each component is kept in the components folder. And then the components are separated into their own folders, which contain sub components if any.

## interceptors
There is currently only a single interceptor. This interceptor adds an authentication token to all outgoing HTTP requests for use within the [[Security Architecture]] of Assignforce.

## model
The model of the web client is made up of all the classes used to interact with our [[RESTful API]] and classes to display data within components. The model contains classes for Address, Batch, Building, Curriculum, Focus, Room, Setting, Skill, Trainer, Unavailability.

## services
The services contains sub-folders for groups of services within the application. This includes services for the API, Auth0 authorization, S3 credentials, and a service for finding urls within the web client.
