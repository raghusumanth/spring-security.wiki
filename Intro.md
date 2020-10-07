OAuth2
OIDC: Open ID Connect
JWT: Java Web Token

passing cred between layers or saving cred in database causes vulnerability and risk of exposing the cred to hackers or ingestion vulnarabilities. As no of applications grows each app needs its own authentication/authorization. SingleSignOn autenticate once and get keys to access all the applications they are authorized for. Federated Identity where authentication via thrid party like google and share the identity with the application. Microservices authentication.

tokens: Credentials transmitted in the header
Headername: Authentication
Headervalue: Basic+ Base64(username:password)
ex: Authorization :Basic Yjdkkdkdliemlsie443

Basic Authentication: each hop of a service need to request LDAP server for authentication to verify identity and get identity details.

Token Authenticatoin: A token is fetched from Identity Provider. 

Basic Authentication
Authorizatoin: Basic eexldijeksl

Token:
Authorization: Bearer ejskslskdk 

To limit damage when exposed tokens have an expirytime if exposed.
These type of tokens are called Opaque Tokens-by Reference
This is the reference to the resource.

Another type of tokens is called ByValue Token which will include state information within it.
username,email, bearer, expirytime. hence eliminating need for calling identity provider.
These tokens are generally signed by providers. ByValue is generally preferred as it saves the hops to identity provider.


Evolution of Security tokens:
1990s: Kerberous Protocol specific
2002: SAML protocol specific
2015 JSON Protocol agnostic

JWT:
Light Weight(JSON map of information)
Verifiable(Digitally Signed and Base64 url encoded)
Protocol Agnostic(Can be used standalone)

Introducing Json Web Tokens:






