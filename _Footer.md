# Architecture overview



| Figure Name  | URL | Short Info |
|-----------|-----------|-----------|  
| Domain name | konsulentskolen.info | Points to the angular client |
| Static React App| https://gienjulteststorage.z1.web.core.windows.net/ | Client app frontend |
|Web API |https://gienjultestapi.azurewebsites.net/ | Web api used by client to fetch and post data |
|IdentityServer | konsulentskolen-prod-ids.azurewebsites.net |OpenID Connect and OAuth 2.0 framework for ASP.NET Core 2|
|Azure Active Directory app |  |Used for authenticating Capgemini employees |
|Database | | Database for the Web Api|
|Database  | | Database for IdentityServer |

# Deployment and Technologies in use
|Figure Name | Technology | Deployment Technology |
|-----------|:-----------:|-----------:|
| Angularclient | Angular 7 | Azure Web App |  
| Web API| .NET Core 3 | Azure Web App |
| IdentityServer| .NET Core 2 | Azure Web App |
| Database| Azure SQL database| Azure SQL database |
| Database| Azure SQL database| Azure SQL database |
| Azure Active Directory app| Azure Active Directory App| Azure Active Directory |

#Users and Authentication
IdentityServer is responsible for authenticating and authorization of users.
The following users and roles exists in the system:

- **Anonymous users**
Not logged in users can view a basic set of data
View communities, communities details, and a teaser information of the three passed events 
- **Registered user**
Registered users with non-Capgemini username and password authentication can view all data about communities and events, but needs to request to attend public events
- **Capgemini user**
Users authenticated with capgemini Active directory can view all data about and subscribe to communities and join events
- **Core user**
A role defined for core members and community leaders can edit community information for their respective community, and create/edit events for all communities. In the codebase this role is also called "Superuser".
- **Admin users**
A role defined for admin users that can create communities and assign leaders to communities.
 
IdentityServer uses Capgemini Active directory for authenticating Capgemin employees, and .NET Core Identity for managing roles and authenticate non-Capgemini users.
