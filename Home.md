Welcome to the worksamplesluizaciobanu wiki!

What is keycloak?
SSO: Users authenticate with Keycloak rather than individual applications. 
This means that your applications don't have to deal with login forms, authenticating users, and storing users. Once logged-in to Keycloak, users don't have to login again to access a different application.
This also applied to logout. Keycloak provides single-sign out, which means users only have to logout once to be logged-out of all applications that use Keycloak.
web apps and RESTful web services with OAuth 2.0 and OpenID Connect support.
Authenticate users without code
The app will obtain two different tokens: one that the app will use to authenticate the user; another token to securely invoke restful apis and services

OAuth 2.0 Framework[11] and Bearer Token Usage
OAuth 2.0 is the industry-standard protocol for authorization.
Resource services are protected with OAuth 2.0 access tokens. An application requests an access token at the OAuth 2.0 authorization service token endpoint and presents the access token to the resource service when requesting a resource. (e.g. VAT validation API)
OpenID Connect (OIDC) is an authentication protocol that is an extension of OAuth 2.0. While OAuth 2.0 is only a framework for building authorization protocols and is mainly incomplete, OIDC is a full-fledged authentication and authorization protocol. OpenID Connect specifies a RESTful HTTP API, using JSON as a data format.

Identification: verify the identity of a user
Authentication: verifying the credentials of the client/user
Authorisation: giving access/permission, often based on roles by specific product/app/VAS

What is the difference between identity and credentials?


