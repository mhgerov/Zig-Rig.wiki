The user integration will be done using AWS Amplify. AWS Amplify is an Authentication module that provides Authentication APIs and building blocks for developers who want to create user authentication experiences.

In this app we will be using a basic form of AWS Amplify with integrated Cognito to allow a user to sign up and sign in. Upon signing in Cognito will supply an accessToken, idToken, and a refreshToken. These tokens will be used to supply any saved files from the database in relation to the user using authorized routes.
AWS Amplify sign up and sign in
Import { auth } from ‘aws-amplify’;
Inside AWS amplify we will be using the prebuilt methods to allow user signUp, signIn, signOut as well as the authentication and authorization for each user.

## Amplify
AWS Amplify is an open source JavaScript library that is used for interacting with cloud servers that use JavaScript applications. Amplify is broken into categories to help developers programmatically use best practices and deliver a scalable and secure experience to their customers.

Amplify uses already implemented technologies from AWS to do a variety of services such as Authorization where you can utilize Amazon Cognito to receive OIDC (OpenID Connect, an authentication layer on top of OAuth 2.0) JWT tokens. Amazon Cognito also utilizes common functionality such as MFA (Multi Factor Authentication, a security system that requires more than one method of authentication from independent categories of credentials to verify user identity.). 

## Cognito
Amazon Cognito provides Authentication, Authorization, and User Management for your web and mobile applications. Your users can sign indirectly using a username and password or through a third-party such as Facebook, Amazon, or Google.

The two main components of Cognito are the User Pools and Identity Pools. You are able to use User Pools and Identity Pools together or separately.
### User Pools
A user pool is a user directory in Amazon Cognito. With a User Pool, your users can sign in to your web or mobile applications through Amazon Cognito. Your users can also sign in through social identity providers like Facebook or Amazon, and through SAML identity providers. Whether your users sign in directly or through a third party, all members of the user pool have a directory profile that you can access through an SDK.

User Pools Provide
- Sign-Up and Sign-In services.
- Social Sign-In with Facebook, Google, and Login with Amazon.
- User Directory Management and User Profiles
- Security features such as Multi Factor Authentication, checks for compromised credentials, account takeover protection, and phone and email verification.
- Customized workflows and user migration through AWS Lambda triggers.

### Identity Pools
With an Identity Pool, your users can obtain temporary AWS credentials to access AWS services, such as Amazon S3 and DynamoDB. Identity Pools support anonymous guest users, as well as a multitude of identity providers that you can use to authenticate users for identity pools. The two that are used for this app follow: 
- Amazon Cognito User Pools
- OpenID Connect providers.

In order to save user profile information, the identity pool needs to be integrated with a User Pool.

authorization will require specific routing to a path similar to /saved/:user where the token will be used in the :user params. There are still more methods on Auth from AWS-Amplify that will be used to authorize routes mainly the method withAuthenticator.

In general the authentication will wrap the entire App and be used to gain access to the entire app as well as load a "Dashboard" for each user with a sidebar that pops out to access the saved projects for that specific user, as well as allow for logging out. 

https://aws.github.io/aws-amplify/media/authentication_guide

### Requirements
Create an AWS account. - (this is necessary to be able to use the Amazon Amplify and Cognito technologies as well as being able to access the User pools.)
