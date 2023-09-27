# ER: Requirements Specification Component

> Project vision.

## A1: Travellers

Travellers is a web-system currently in the process of developing. This product is designed with individual users in mind, catering to those who wish to share their travel experiences and discover what fellow travellers are doing in specific cities or countries.

The primary aim of this project is to create a social media website that serves as a global hub for travellers around the world, allowing them to connect and exchange their individual experiences. Users have the ability to share their travel stories, access content related to the countries they are visiting, and communicate with both local residents and fellow travellers.

The user base is categorized into distinct groups, each assigned specific permissions and roles. A dedicated team of administrators is responsible for supervising the website, equipped with the authority to manage user accounts and posts, thereby ensuring an enjoyable and secure experience for all users.

Visitors to the platform have access to the registration and login pages, as well as static pages. Registered users, on the other hand, possess several privileges, including the ability to search, join, and contribute content to various groups. They can also propose the creation of new groups, with group owners having full control over group activities. Furthermore, registered users can track the activities of other users within the community.

The platform will feature a responsive design, ensuring users enjoy a seamless browsing experience, regardless of their device, whether it be a desktop computer, tablet, or smartphone. The product will prioritize user-friendly navigation and deliver an exceptional overall user experience. 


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

|<div align="center">Identifier</div>|<div align="center">Name</div>|<div align="center">Priority</div>|<div align="center">Description</div>|
|-|-|-|-|
|US|Placeholders in Help Form|Medium|As a user, I want to see placeholders in help form so that I can understand the expected format or content for each input field, making it easier for me to provide the relevant information when submitting my questions or feedback.
|US|Contextual Error Messages|Medium|As a user, I want to receive contextual error messages when I do something wrong in the website, or incomplete/incorrect information, so that I can quickly identify and understand the issues and correct them as needed.
|US|Contextual Help|Medium|As a user, I want access to contextual help within the system so that I can receive relevant guidance or information based on my current context or the task I'm trying to accomplish, enhancing my overall user experience and making it easier to use the system effectively.
|US|Consult About Us|Medium|As a user, I want to access an "About Us" section in the system so that I can learn more about the organization, its mission, history, and the people behind it, helping me to better understand the context and purpose of the system.
|US|Visit Main Features Page|Medium|As a user, I want to view a list of the main features and functionalities of the system so that I can quickly grasp the capabilities it offers and determine if it meets my needs and expectations.
|US|Visit FAQ/Help Page|Medium|As a user, I want to access a Frequently Asked Questions (FAQ) section in the system so that I can find answers to common questions and troubleshoot issues on my own, improving my user experience and reducing the need for support.

<div align="center">
Table 2: User user stories
</div>

#### 2.2. Visitor

|<div align="center">Identifier</div>|<div align="center">Name</div>|<div align="center">Priority</div>|<div align="center">Description</div>|
|-|-|-|-|
|US|Registration|High|As a visitor, I want to be able to register for an account in the system by providing my information, including a valid email address and a secure password, to create a new account and access the system's services.
|US|Log-in|High|As a visitor, I want the ability to log into the system by providing my credentials so that I can access my account and its features securely.
|US|OAuth API Registration|Low|As a visitor, I want to register in Travellers using my Google account, so that I don't have to create a new account just to access the website.
|US|OAuth API Log-in|Low|As a visitor, I want to log-in in Travellers using my Google account, so that I can acess the system's services.
|US|Password Recovery|Medium|As a visitor, I want the ability to recover my forgotten password so that I can regain access to my account in case I forget my password. 

<div align="center">
Table 3: Visitor user stories
</div>

#### 2.3. Traveller

|<div align="center">Identifier</div>|<div align="center">Name</div>|<div align="center">Priority</div>|<div align="center">Description</div>|
|-|-|-|-|
|US|Delete Account|Medium|As a traveller, I want the option to delete my account, so that I can permanently remove my presence from the system when I no longer wish to use it.
|US|View my profile|High|As a traveller, I want the ability to view my profile information so that I can see and review the details associated with my account, such as my personal information and settings.
|US|Edit profile|High|As a traveller, I want to be able to edit my profile details so that I can keep my information up-to-date and accurate, including my personal information, contact details, and preferences.
|US|Support Profile Picture|Medium|As a traveller, I want the option to upload and set a profile picture so that I can personalize my profile and make it more visually identifiable to others using the system.
|US|View Personal Notifications|Medium|As a traveller, I want to view my personal notifications within the system so that I can stay informed about important updates, messages, or alerts relevant to my account and activities.
|US|Appeal for Unblock|Low|As a traveller, I want the ability to submit an appeal to unblock my account, so that I can have my access reinstated, provide additional information, or address any issues that led to the blockage.
|US|Exact Match Search |High|As a traveller, I want to perform an exact match search so that I can find specific items or information that exactly match the criteria I provide, ensuring precise and accurate search results.
|US|Full-text Search|High|As a traveller, I want the capability to perform a full-text search so that I can find items or information based on keywords or phrases, allowing for broader and more comprehensive search results.
|US|Search over Multiple Attributes|Medium|As a traveller, I want to be able to search over multiple attributes or fields in the system so that I can narrow down my search by specifying criteria across various aspects, such as name, location, date, and more.
|US|Search Filters|Medium|As a traveller, I want access to search filters so that I can refine my search results by applying filters such as date range, category, location, and other relevant attributes, making it easier to find what I need.
|US|Ordering of Results|Low|As a traveller, I want the option to order or sort search results so that I can arrange them in a way that is most useful to me, such as by relevance, date, popularity, or other relevant criteria. This helps me quickly identify the most relevant information.

<div align="center">
Table 4: Traveller user stories
</div>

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

<div align="center">
Table 6: Group Member user stories
</div>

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
GROUP2346, 28/09/2023

* Francisco Campos, up202108735@up.pt (Editor)
* António Romão, up202108704@up.pt
* Henrique Pinheiro, up202108879@up.pt