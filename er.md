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
  <img src="./uploads/e3184b330a253aeb3d455c81f76fd30f/travellers-actors.png" />
</div>

<div align="center">Figure 1: Travellers Actors</div>
<br/>

| Identifier | Description |
|-|-|
| User | Common user, which has access to generic information of the website (about us, contact us, ...). It must be signed in to have acess to the feed|
| Visitor | User which has not logged in or created an account yet. It can only access the generic pages and login/register pages|
| Traveller | Authorized user, which has acess to all common functionalities of Travellers: have a personalized feed, post content, comment on other's posts, enter groups, ...|
| Group Owner | Traveller which has created a group (with the authorization of one admin). He can manage the group content and its members|
| Group Member | Traveller which has entered a group|
| Admin | Authenticated user that is responsible for the management of all travellers, and moderation of all the social network |
| OAuth API | External OAuth API that can be used to register or authenticate into the system. |

<div align="center">Figure 1: Travellers Actors Description</div>




### 2. User Stories

> User stories organized by actor.  
> For each actor, a table containing a line for each user story, and for each user story: an identifier, a name, a priority, and a description (following the recommended pattern).

#### 2.1. Actor 1

#### 2.2. Actor 2

#### 2.4. Group Owner
#### 2.2.4 Group Owner

<table>
<tr>
<td>

**Identifier**
</td>
<td>

**Name**
</td>
<td>

**Priority**
</td>
<td>

**Description**
</td>
</tr>
<tr>
<td>US 				</td>
<td>Edit Group Information</td>
<td>high</td>
<td>
As a Group Owner, I want to edit informations, the name and the description, of the group, so that it is clearly defined for other travellers.
</td>
</tr>
<tr>
<td>US 				</td>
<td>Remove member</td>
<td>high</td>
<td>
As a Group Owner, I want to remove or block a member, so that they can no longer access the information and post in the group.
</td>
</tr>
<tr>
<td>US				</td>
<td>Add to group</td>
<td>medium</td>
<td>
As a Group Owner, I want to add someone to the group, so that they can access the information and post in the group.
</td>
</tr>
<tr>
<td>US 				</td>
<td>Remove post from group</td>
<td>medium</td>
<td>
As a Group Owner, I want to remove a post from the group, so that its information is no longer visible for other users.
</td>
</tr>
<tr>
<td>US </td>
<td>Give Ownership</td>
<td>medium</td>
<td>
As a Group Owner, I want to assign ownership of my group so that it can be managed by more than one person.
</td>
</tr>
<tr>
<td>US				</td>
<td>Request New Location Creation Notification</td>
<td>medium</td>
<td>
As the Group Owner, I want to receive request notifications when someone proposes a new location, so that there are only real locations in the group.
</td>
</tr>
</table>

Table 5: Group owner user stories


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
* Henrique Pinheiro, up202108879@up.pt
* António Romão, up202108704@up.pt