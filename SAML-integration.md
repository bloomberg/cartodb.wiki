### SAML integration for Single Sign-On (SSO)
[SAML](https://en.wikipedia.org/wiki/Security_Assertion_Markup_Language) is a standard to establish trust relationship between service providers. I.e.:

1. A data format to exchange authentication and authorization - referred as SAML protocol;
2. How these messages are exchanged in a given transport, e.g.: http or soap - referred as SAML bindings;
3. Specify how data and services providers address a given use case - referred as SAML profiles.

This is helpful for the on-site premises instance but can be extended to any other instance (e.g.: services running in different private clouds.)

### Use Case 1: SAML authentication (simplified version of Web [profile](https://en.wikipedia.org/wiki/Security_Assertion_Markup_Language#The_SAML_Use_Case))

1. User is currently logged into a company system (who is already authenticated)
2. The existing system launches a browser and posts a SAML response to cartodb instance 
3. This new POST request is handled by the new route.
   # Cartodb parses the SAML response via ruby-saml gem, which does the singnature check and validates the user
   # A new model SamlUser maps this user to an existing user in the cartodb system

### Use Case 2: Creating users
1. Create an organization with it's owner user
2. Login as org admin user, go to the existing 'create new user' via 'You organization'. 
3. Org owner tries to create a new user with all the existing fields, with 1 more field called 'external user id' as it will be POSTed by the SAML response in the above mentioned Saml authetication usecase.


###Implementation details
#### Model
SamlUser model will list the 'saml_user_id' and it's corresponding 'cartodb_username'. The postgres table will have all the allowed user listed there, it will be a map from the external ids to the existing cartodb usernames.
All these users will be organization users.

#### Route
A new route will be added for saml login

#### Controller
A new controller will handle the saml response along with a new warden strategy for SAML, if user is a valid user then it will impersonate it's corresponding native cartodb user

#### Config file
A new section for the SAML configuration will be added to the app_config.

1. URL to get the saml config details
2. This section can also list any other URLs to get the details for getting user details from the organizations internal DB or services, currently we are entering the details manually at the admin page.


