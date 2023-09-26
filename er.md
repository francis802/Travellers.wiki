# ER: Requirements Specification Component

> Project vision.

## A1: Project Name

> Goals, business context and environment.  
> Motivation.  
> Main features.  
> User profiles.


---


## A2: Actors and User stories

> Brief presentation of the artifact goals.

### 1. Actors
For the *Travellers* system, the actors are represented in Figure 1 and described in Table 1.

<div align="center">
  <img src="./uploads/c4d283f7a3fcd1df8c957730770437b7/final-travellers-actors.png" />
</div>

<div align="center">Figure 1: Travellers Actors</div>
<br/>

| <div align="center">Identifier</div> | <div align="center">Description</div> |
|-|-|
| User | Common user, which has access to generic information of the website (about us, contact us, ...). It must be signed in to have acess to the feed|
| Visitor | User which has not logged in or created an account yet. It can only access the generic pages and login/register pages|
| Traveller | Authorized user, which has acess to all common functionalities of Travellers: have a personalized feed, post content, comment on other's posts, enter groups, ...|
| Group Owner | Traveller which has created a group (with the authorization of one admin). He can manage the group content and its members|
| Group Member | Traveller which has entered a group. He is able to see specific content from the group he's entered, and post content related to the group.|
| Admin | Authenticated user that is responsible for the management of all travellers, and moderation of all the social network. He can also post and use the website like a traveller |
| OAuth API | External OAuth API that can be employed for system registration or user authentication. |

<div align="center">Figure 1: Travellers Actors Description</div>

### 2. User Stories

> User stories organized by actor.  
> For each actor, a table containing a line for each user story, and for each user story: an identifier, a name, a priority, and a description (following the recommended pattern).

#### 2.1. User

#### 2.2. Visitor

#### 2.3. Traveller

#### 2.4. Group Owner

|<div align="center">Identifier</div>|<div align="center">Name</div>|<div align="center">Priority</div>|<div align="center">Description</div>|
|-|-|-|-|
|US|Edit Group Information|High|As a Group Owner, I want to edit informations, the name and the description, of the group, so that it is clearly defined for other travellers.
|US|Remove member|High|As a Group Owner, I want to remove or block a member, so that they can no longer access the information and post in the group.
|US|Add to group|Medium|As a Group Owner, I want to add someone to the group, so that they can access the information and post in the group.
|US|Remove post from group|Medium|As a Group Owner, I want to remove a post from the group, so that its information is no longer visible for other users.
|US|Give Ownership|Medium|As a Group Owner, I want to assign ownership of my group so that it can be managed by more than one person.
|US|Request New Location Creation Notification|Medium|As the Group Owner, I want to receive request notifications when someone proposes a new location, so that there are only real locations in the group.

<div align="center">
Table 5: Group owner user stories
</div>

#### 2.5. Group Member

#### 2.6. Admin

|<div align="center">Identifier</div>|<div align="center">Name</div>|<div align="center">Priority</div>|<div align="center">Description</div>|
|-|-|-|-|
|US|Administrator Account Management|Medium|As an Administrator, I want to have my own secure account on the system, so that I can access administrative tools and functions necessary for managing the platform effectively.
|US|User Account Administration|High|As an Administrator, I want the ability to search for user accounts, view user details, edit user information, and create new user accounts when necessary, so that efficient management of user data and accounts on the platform is guaranteed.
|US|User Account Blocking and Unblocking|Medium|As an Administrator, I want the capability to block or unblock user accounts as needed, so that i can enforce user restrictions or grant access based on specific circumstances or policy violations.
|US|User Account Deletion|Medium|As an Administrator, I want to be able to delete user accounts when necessary, so that I can ensure that inactive or problematic accounts are removed from the system to maintain platform integrity and security.
|US|Remove group|Low|As an Administrator, I want the ability to remove a country or city from the platform, so that I'm allowed to eliminate invalid or inappropriate content.
|US|Approve group proposals|Medium|As an Administrator, I want to be able to approve proposals for new countries or cities submitted by authenticated users, so that I can enable the addition of these locations to the platform.
|US|User Membership promotion|Low|As an Administrator, I want to be able to promote other user to the status of Admin or Group Owner, so that I can have more human resources taking care of the logistics of the social network.

<div align="center">
Table 7: Admin user stories
</div>

### 3. Supplementary Requirements

> Section including business rules, technical requirements, and restrictions.  
> For each subsection, a table containing identifiers, names, and descriptions for each requirement.

#### 3.1. Business rules

#### 3.2. Technical requirements

#### 3.3. Restrictions


---


## A3: Information Architecture

> Brief presentation of the artifact goals.


### 1. Sitemap

> Sitemap presenting the overall structure of the web application.  
> Each page must be identified in the sitemap.  
> Multiple instances of the same page (e.g. student profile in SIGARRA) are presented as page stacks.


### 2. Wireframes

> Wireframes for, at least, two main pages of the web application.
> Do not include trivial use cases.


#### UIxx: Page Name

#### UIxx: Page Name


---


## Revision history

Changes made to the first submission:
1. Item 1
1. ...

***
GROUP2346, 26/09/2023

* Francisco Campos, up202108735@up.pt (Editor)
* António Romão, up202108704@up.pt
* Henrique Pinheiro, up202108879@up.pt