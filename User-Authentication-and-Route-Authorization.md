The user integration will be done using AWS Amplify. AWS Amplify is an Authentication module that provides Authentication APIs and building blocks for developers who want to create user authentication experiences.

In this app we will be using a basic form of AWS Amplify with integrated Cognito to allow a user to sign up and sign in. Upon signing in Cognito will supply an accessToken, idToken, and a refreshToken. These tokens will be used to supply any saved files from the database in relation to the user using authorized routes.
AWS Amplify sign up and sign in
Import { auth } from ‘aws-amplify’;
Inside AWS amplify we will be using the prebuilt methods to allow user signUp, signIn, signOut as well as the authentication and authorization for each user.

authorization will require specific routing to a path similar to /saved/:user where the token will be used in the :user params. There are still more methods on Auth from AWS-Amplify that will be used to authorize routes mainly the method withAuthenticator.

In general the authentication will wrap the entire App and be used to gain access to the entire app as well as load a "Dashboard" for each user with a sidebar that pops out to access the saved projects for that specific user, as well as allow for logging out. 

https://aws.github.io/aws-amplify/media/authentication_guide

### Requirements
Create an AWS account.