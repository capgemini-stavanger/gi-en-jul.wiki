
![Architecture image](https://raw.githubusercontent.com/capgemini-stavanger/gi-en-jul/master/assets/architecture.png)

| Figure Name  | URL | Short Info |
|-----------|-----------|-----------|  
| Static React App| https://gienjulteststorage.z1.web.core.windows.net/ | Client app frontend |
| Web API |https://gienjultestapi.azurewebsites.net/ | Web API used by client to fetch and post data |
| Auth0| https://dev-r7fmessb.eu.auth0.com/api/v2/ | User management and restrictions |
| Table Storage | Azure portal | Table Storage for data used by API |


# Users and Authentication
Auth0 is responsible for authenticating and authorization of users.

[Auth0 docs](https://auth0.com/docs)

[Auth0 API](https://auth0.com/docs/api)

The following users and roles exists in the system:

- **Anonymous users**
Not logged in users can view landingpage and register as Giver
- **Institution user**
Users managed by induvidial institutions with the possibility to add new Recipients(families)
- **Admin user**
Users managed by Gi en jul administrators. 
They can see data for their location, and suggest families to givers
 