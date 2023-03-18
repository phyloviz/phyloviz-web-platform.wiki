# Authentication

> In this section, we describe the authentication process for the PHYLOViZ Web Platform.

The authentication sequence is shown in the below image.
<div align="center">
  <img src="https://user-images.githubusercontent.com/74548852/224966403-46b6d311-e96d-42db-b89a-f07dbd0be698.png" alt=“Authentication Sequence”>
</div>

## Keycloak

As shown in the above image, we use the [Keycloak](https://www.keycloak.org/) server to authenticate the users. The Keycloak is an open source software product to allow single sign-on with Identity and Access Management aimed at modern applications and services. It is configured to use the [OpenID Connect](https://openid.net/connect/) protocol. 

<div align="center">
  <img src="https://www.xpand-it.com/wp-content/uploads/2020/06/Keycloak-logo.png" alt=“Keycloak”>
</div>

Keycloak is an open-source Identity and Access Management (IAM) solution that provides features such as authentication, authorization, and user management. It supports various protocols such as OAuth2, OpenID Connect, and SAML for authentication and authorization.

In the context of this application, Keycloak acts as an OpenID identity provider that authenticates users and issues access tokens that can be used to access protected resources.

## Gateway

Spring Cloud Gateway is used as an OpenID client, that will authenticate users using Keycloak's OIDC capabilities. Once the user is authenticated, Spring Cloud Gateway will use the Access Token received from Keycloak to forward requests to the appropriate microservice.

## Microservices

The microservices, as OpenID resource servers, will validate the Access Token received from Spring Cloud Gateway to ensure that the user is authorized to access the requested resource.

## Authentication Process

The following is a high-level overview of the authentication process:

1. The user sends a request to access a protected resource.
2. Spring Cloud Gateway intercepts the request and redirects the user to Keycloak's login page.
3. The user enters their credentials on Keycloak's login page and submits the form.
4. Keycloak authenticates the user and generates an Access Token, which includes the user's identity and authorization information.
5. Keycloak sends the Access Token back to Spring Cloud Gateway through User-Agent redirection.
6. Spring Cloud Gateway receives the Access Token and stores it in a session cookie.
7. Spring Cloud Gateway forward the request to the appropriate microservice and relays the Access Token.
8. The microservice receives the request and validates the Access Token via introspection to ensure that the user is authorized to access the requested resource.
9. If the Access Token is valid, the microservice processes the request and sends a response back to Spring Cloud Gateway.
10. Spring Cloud Gateway receives the response and forwards it back to the user.

## Configuration

Our repo includes a keycloak config containing the client and providers required, but, since secrets are not included, you must configure them yourselves.

To do so, follow these steps:

### Configure the Keycloak Server:

1. Login to the Keycloak server administration console
2. Navigate to the realm where you want to create the client
3. Click on "Clients" in the left-hand menu
4. Select the "phyloviz-web-platform-client" client
5. In the "Credentials" tab, press save, regenerate and then copy the "Secret" value to your clipboard.

### Configure the Spring Gateway and Microservices

1. Open the `application.yml` file in each microservice and the gateway.
2. Replace the `client-secret` property with the "Secret" from your clipboard.