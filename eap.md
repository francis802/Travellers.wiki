# EAP: Architecture Specification and Prototype

> Project vision.

## A7: Web Resources Specification

> Brief presentation of the artifact's goals.

### 1. Overview
| Modules | Description |
|---------|-------------|
| M01: Authentication | Web resources associated with user authentication and registration, with features such as login/logout and registration. |
| M02: Users | Web assets associated with access to user details, including their home page, profile page and editing of profile data, chats with other users and management of personal notifications. |
| M03: Administration | Web resources associated with applying the terms of service, blocking and unblocking users, deleting comments, updating static pages and managing groups.|
| M04: Posts | Web resources associated with posts such as their creation, editing, deletion and visualization.|
| M05:Search | Web resources that correspond to search functionalities, including the search for users, groups and comments with different types of privileges.|
| M06: Groups | Web resources associated with creating, editing and deleting groups/subgroups and relationships between them. |


### 2. Permissions
| Identifier | Name | Description |
|------------|------|-------------|
|PUB | Public | Users without privileges. |
| USR | User | Authenticated users. |
| OWN | Owner | Users that own information (posts, comments, profile). |
| GOWN | Group Owner | Users that own a group. |
| ADM | Administrator | System administrators. |
| BND |Banned| Banned users. |

### 3. OpenAPI Specification

> OpenAPI specification in YAML format to describe the vertical prototype's web resources.

> Link to the `a7_openapi.yaml` file in the group's repository.


```yaml
openapi: 3.0.0

...
```

---


## A8: Vertical prototype

> Brief presentation of the artifact goals.

### 1. Implemented Features

#### 1.1. Implemented User Stories

> Identify the user stories that were implemented in the prototype.  

| User Story reference | Name                   | Priority                   | Description                   |
| -------------------- | ---------------------- | -------------------------- | ----------------------------- |
| US01                 | Name of the user story | Priority of the user story | Description of the user story |

...

#### 1.2. Implemented Web Resources

> Identify the web resources that were implemented in the prototype.  

> Module M01: Module Name  

| Web Resource Reference | URL                            |
| ---------------------- | ------------------------------ |
| R01: Web resource name | URL to access the web resource |

...

> Module M02: Module Name  

...

### 2. Prototype

> URL of the prototype plus user credentials necessary to test all features.  
> Link to the prototype source code in the group's git repository.  


---


## Revision history

Changes made to the first submission:
1. Item 1
1. ..

***
GROUPYYgg, DD/MM/20YY
 
* Group member 1 name, email (Editor)
* Group member 2 name, email
* ...