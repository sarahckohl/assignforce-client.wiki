![Revature](https://github.com/pjw6193/caliber/blob/master/images/rev-brand.png) 

## Authentication and Authorization

AssignForce achieves both authentication and authorization by utilizing Auth0 with Java Web Tokens (JWTs). This simplifies the security portion of the workflow in the back-end by delegating these tasks, along with user management, to a third-party service. 

## Authentication Flow

Auth0 has a feature that allows an administrator to manage the users that are able to login to the application and also assign user roles; in this case the two user roles are Senior Vice President (SVP) and Trainers.

Attempting to login will invoke the authentication mechanism to collect and process the user provided details. The details will be passed to an authentication manager which will 