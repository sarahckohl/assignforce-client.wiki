![Revature](https://github.com/pjw6193/caliber/blob/master/images/rev-brand.png) 

## Authentication and Authorization
AssignForce achieves both authentication and authorization by utilizing Auth0 with Java Web Tokens (JWTs). This simplifies the security portion of the workflow in the back-end by delegating these tasks, along with user management, to a third-party service. 

## Authentication Flow
Users login through an Auth0 prompt when loading the Assignforce client. Their login credentials are sent to Auth0 to validate. Upon successful validation, they are sent back an access Jason Web Token. The access token is stored within the client and is valid for 2 hours. After which, the user needs to login again to acquire another valid access token.

When the user makes a request to the API, the access token is sent in the header of the HTTP request. This is then validated by the gateway and by the receiving microservice for extra redundancy. The gateway only validates the basic claims of the token and does not concern itself with role based authentication details. The service receiving the request then authenticates the basic claims again and then checks the roles and subject of the access token.

## The Access Token
The access token is made of several claims including audience, issuer, issued at, expiration, and authorized party. All of these requirements are validated by the API. Additionally, the token contains an array of roles and scopes.

## Roles
New trainers are added by the administrator of the Auth0 domain as well as their roles. There are two roles, the Senior Vice President (SVP) and Trainers.