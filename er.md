# ER: Requirements Specification Component

> Travellers aims to be the global hub where wanderlust meets community. We envision a world where individuals share, connect, and explore together, creating an inclusive space for unforgettable travel experiences.

## A1: Travellers

Travellers is a web-system currently in the process of developing. This product is designed with individual users in mind, catering to those who wish to share their travel experiences and discover what fellow travellers are doing in specific cities or countries.

The primary aim of this project is to create a social media website that serves as a global hub for travellers around the world, allowing them to connect and exchange their individual experiences. Users have the ability to share their travel stories, access content related to the countries they are visiting, and communicate with both local residents and fellow travellers.

The user base is categorized into distinct groups, each assigned specific permissions and roles. These users are called Travellers, and they have access to all of the basic features of the social network: entering groups, managing friend requests, and posting their travel experiences. Every Traveller can belong to any group (and be a Group Member), but only a select few can be group Owners. They only exist either by admin promotion when proposed the creation of a new group, or promoted by other Group Owner to help him manage his group. A dedicated team of administrators is responsible for supervising the website, equipped with the authority to manage user accounts and posts, thereby ensuring an enjoyable and secure experience for all users.

Visitors to the platform have access to the registration and login pages, as well as static pages. Registered users, on the other hand, possess several privileges, including the ability to search, join, and contribute content to various groups. They can also propose the creation of new groups, with group owners having full control over group activities. Furthermore, registered users can track the activities of other users within the community.

The platform will feature a responsive design, ensuring users enjoy a seamless browsing experience, regardless of their device, whether it be a desktop computer, tablet, or smartphone. The product will prioritize user-friendly navigation and deliver an exceptional overall user experience. 


---


## A2: Actors and User stories

This artifact contains the specification of the actors and their user stories, so *Travellers* has an agile documentation of the project's requeriments

### 1. Actors
For the *Travellers* system, the actors are represented in Figure 1 and described in Table 1.

<div align="center">
  <img src="./uploads/c4d283f7a3fcd1df8c957730770437b7/final-travellers-actors.png" />
</div>

<div align="center">Figure 1: Travellers Actors</div>

| <div align="center">Identifier</div> | <div align="center">Description</div> |
|-|-|
| User | Common user, which has access to generic information of the website (about us, contact us, ...). It must be signed in to have acess to the feed|
| Visitor | User which has not logged in or created an account yet. It can only access the generic pages and login/register pages|
| Traveller | Authorized user, which has acess to all common functionalities of Travellers: have a personalized feed, post content, comment on other's posts, enter groups, ...|
| Group Owner | Traveller which has created a group (with the authorization of one admin). He can manage the group content and its members|
| Group Member | Traveller which has entered a group. He is able to see specific content from the group he's entered, and post content related to the group.|
| Admin | Authenticated user that is responsible for the management of all travellers, and moderation of all the social network. He can also post and use the website like a traveller |
| OAuth API | External OAuth API that can be employed for system registration or user authentication. |

<div align="center">Table 1: Travellers Actors Description</div>

### 2. User Stories

For *Travellers*, consider the following user stories, divided by each main actor.

#### 2.1. User

|<div align="center">Identifier</div>|<div align="center">Name</div>|<div align="center">Priority</div>|<div align="center">Description</div>|
|-|-|-|-|
|US01|Placeholders in Help Form|Medium|As a user, I want to see placeholders in help form so that I can understand the expected format or content for each input field, making it easier for me to provide the relevant information when submitting my questions or feedback.
|US02|Contextual Error Messages|Medium|As a user, I want to receive contextual error messages when I do something wrong in the website, or incomplete/incorrect information, so that I can quickly identify and understand the issues and correct them as needed.
|US03|Contextual Help|Medium|As a user, I want access to contextual help within the system so that I can receive relevant guidance or information based on my current context or the task I'm trying to accomplish, enhancing my overall user experience and making it easier to use the system effectively.
|US04|Consult About Us|Medium|As a user, I want to access an "About Us" section in the system so that I can learn more about the organization, its mission, history, and the people behind it, helping me to better understand the context and purpose of the system.
|US06|Visit FAQ/Help Page|Medium|As a user, I want to access a Frequently Asked Questions (FAQ) section in the system so that I can find answers to common questions and troubleshoot issues on my own, improving my user experience and reducing the need for support.
|US07|Responsive Design|Medium|As a user, I want the platform to be responsive so that it adapts to different devices and screen sizes, ensuring a seamless and user-friendly experience whether I'm using a computer, tablet, or smartphone.
|US08|Visit Terms and conditions page|Low|As a user, I want to access and review the terms and conditions of using the platform so that I can understand the rules, guidelines, and legal obligations associated with my use of the service.

<div align="center">
Table 2: User user stories
</div>

#### 2.2. Visitor

|<div align="center">Identifier</div>|<div align="center">Name</div>|<div align="center">Priority</div>|<div align="center">Description</div>|
|-|-|-|-|
|US09|Registration|High|As a visitor, I want to be able to register for an account in the system by providing my information, including a valid email address and a secure password, to create a new account and access the system's services.
|US10|Log-in|High|As a visitor, I want the ability to log into the system by providing my credentials so that I can access my account and its features securely.
|US11|Password Recovery|Medium|As a visitor, I want the ability to recover my forgotten password so that I can regain access to my account in case I forget my password. 
|US12|OAuth API Registration|Low|As a visitor, I want to register in Travellers using my Google account, so that I don't have to create a new account just to access the website.
|US13|OAuth API Log-in|Low|As a visitor, I want to log-in in Travellers using my Google account, so that I can acess the system's services.

<div align="center">
Table 3: Visitor user stories
</div>

#### 2.3. Traveller

|<div align="center">Identifier</div>|<div align="center">Name</div>|<div align="center">Priority</div>|<div align="center">Description</div>|
|-|-|-|-|
|US14|View my profile|High|As a traveller, I want the ability to view my profile information so that I can see and review the details associated with my account, such as my personal information and settings.
|US15|Edit profile|High|As a traveller, I want to be able to edit my profile details so that I can keep my information up-to-date and accurate, including my personal information, contact details, and preferences.
|US16|Exact Match Search |High|As a traveller, I want to perform an exact match search so that I can find specific items or information that exactly match the criteria I provide, ensuring precise and accurate search results.
|US17|Full-text Search|High|As a traveller, I want the capability to perform a full-text search so that I can find items or information based on keywords or phrases, allowing for broader and more comprehensive search results.
|US18|View Public Timeline|High|As a traveller, I want the ability to view the public timeline of activities or posts within the system so that I can stay updated on what's happening and engage with content from other users.
|US19|View Public Profiles|High|As a traveller, I want to be able to view public profiles of other users so that I can learn more about their activities, interests, and contributions within the system, facilitating better connections and engagement.
|US20|Search for Public Users|High|As a traveller, I want the ability to search for public users within the system so that I can discover and connect with other users who share similar interests or expertise, enhancing my networking and interaction capabilities.
|US21|View Personalized Timeline|High|As a traveller, I want to view a personalized timeline so that I can see posts and updates that match my interests and connections within the system, ensuring a more engaging and relevant experience.
|US22|View User Profiles|High|As a traveller, I want to be able to view user profiles so that I can learn more about other users, their activities, and interests, allowing me to connect and engage effectively.
|US23|Create Post|High|As a traveller, I want to create and publish posts so that I can share my thoughts, content, and updates with others on the platform, facilitating communication and engagement.
|US24|Edit Post|High|As a traveller, I want the ability to edit a post that I've previously made so that I can update the content or correct any errors, ensuring that my posts remain accurate and relevant.
|US25|Delete Post|High|As a traveller, I want the option to delete a post that I've created so that I can remove content that is no longer relevant or that I wish to take down, maintaining control over my posts.
|US26|Edit Comment|Medium|As a traveller, I want to be able to edit a comment that I've previously made on a post so that I can correct mistakes or provide additional information, improving the quality of my contributions and interactions.
|US27|Delete Comment|Medium|As a traveller, I want the option to delete a comment that I've posted on a post so that I can remove comments that are no longer relevant or that I wish to retract, maintaining control over my contributions to discussions.
|US28|Likes on Own Post|Medium|As a traveller, I want the ability to like my own posts so that I can express my appreciation or support for my own content within the system.
|US29|Comments on Own Posts|Medium|As a traveller, I want to be able to comment on my own posts so that I can provide additional context, engage in discussions, or answer questions related to my own content.
|US30|Friend Requests|Medium|As a traveller, I want the option to send friend requests to other users within the system so that I can establish connections and expand my network of contacts for social interactions and networking.
|US31|Delete Account|Medium|As a traveller, I want the option to delete my account, so that I can permanently remove my presence from the system when I no longer wish to use it.
|US32|Support Profile Picture|Medium|As a traveller, I want the option to upload and set a profile picture so that I can personalize my profile and make it more visually identifiable to others using the system.
|US33|View Personal Notifications|Medium|As a traveller, I want to view my personal notifications within the system so that I can stay informed about important updates, messages, or alerts relevant to my account and activities.
|US34|Search over Multiple Attributes|Medium|As a traveller, I want to be able to search over multiple attributes or fields in the system so that I can narrow down my search by specifying criteria across various aspects, such as name, location, date, and more.
|US35|Search Filters|Medium|As a traveller, I want access to search filters so that I can refine my search results by applying filters such as date range, category, location, and other relevant attributes, making it easier to find what I need.
|US36|Search for Posts, Comments, Groups and Users|Medium|As a traveller, I want the ability to search for posts, comments, groups, and users within the system so that I can find relevant content, connect with others, and explore the platform more efficiently.
|US37|Send Friend Requests|Medium|As a traveller, I want to send friend requests so that I can establish connections with other users on the platform and expand my network of contacts.
|US38|Manage Received Friend Requests|Medium|As a traveller, I want to be able to manage and respond to friend requests that I receive from other users, so that I can control my connections effectively.
|US39|Manage Friends|Medium|As a traveller, I want to manage my list of friends so that I can add or remove friends as needed, maintaining a curated and relevant social network.
|US40|Comment on Posts|Medium|As a traveller, I want to be able to comment on posts made by others so that I can engage in discussions, provide feedback, and participate in conversations.
|US41|React to Post|Medium|As a traveller, I want to have the option to react to posts, so that I to express my thoughts and feelings on the content.
|US42|React to Comment|Medium|As a traveller, I want to be able to react to comments on posts so that I can engage with the discussions and express my agreement, disagreement, or appreciation.
|US43|Create Group|Medium|As a traveller, I want to create groups within the system so that I can gather like-minded individuals around specific topics or interests, fostering communities and discussions.
|US45|Local Tag|Medium|As a traveller, I want to easily identify locals from a country/city through a tag, so that I can discover places more frequented by people of said country/city.
|US46|Report Abuse|Medium|As a traveller, I want to be able to report instances of abuse, harassment, or inappropriate content within the system so that I can help maintain a safe and respectful community for all users.
|US47|View Friends’ Feed|Low|As a traveller, I want to view a feed that displays updates and posts from my friends so that I can stay connected with their activities and updates, even though it is of lower priority.
|US48|Tag Friends in Post|Low|As a traveller, I want to have the ability to tag friends in my posts so that I can mention or involve them in discussions, although this feature is of lower priority.
|US49|Request to Join Public Group|Low|As a traveller, I want to be able to request to join public groups that interest me, even though it is of lower priority, to explore and participate in relevant communities.
|US50|Ordering of Results|Low|As a traveller, I want the option to order or sort search results so that I can arrange them in a way that is most useful to me, such as by relevance, date, popularity, or other relevant criteria. This helps me quickly identify the most relevant information.
|US51|Appeal for Unblock|Low|As a traveller, I want the ability to submit an appeal to unblock my account, so that I can have my access reinstated, provide additional information, or address any issues that led to the blockage.
|US52|Manage Post Visibility|Low|As a traveller, I want to have the capability to manage the visibility of my posts, controlling who can see them and when, ensuring that I can share content with the right audience at the right time.
|US72|Send Messages|Medium|As a traveller, I want to be able to send a message to another user so that we can chat.
|US73|Share Post|low|As a traveller, I want to be able to share posts' link with user so that I can easily share my travel experiences and recommendations with others.
|US74|Tag a user in a comment|low|As a traveller, I want to tag another user in a comment so that we can plan and coordinate our journeys more effectively.
|US75|Block user|low|As a traveller, I want to block another so that he/she cannot  access the content of my profile.
|US76|Join Group|Medium|As a traveller, I want join so that i can see the group's posts on my feed.


<div align="center">
Table 4: Traveller user stories
</div>

#### 2.4. Group Owner

|<div align="center">Identifier</div>|<div align="center">Name</div>|<div align="center">Priority</div>|<div align="center">Description</div>|
|-|-|-|-|
|US53|Edit Group Information|Medium|As a Group Owner, I want to edit informations, the name and the description, of the group, so that it is clearly defined for other travellers.
|US54|Remove member|Medium|As a Group Owner, I want to remove or block a member, so that they can no longer access the information and post in the group.
|US57|Give Ownership|Medium|As a Group Owner, I want to assign ownership of my group so that it can be managed by more than one person.
|US58|Request New Location Creation Notification|Medium|As the Admin, I want to receive request notifications when someone proposes a new location, so that there are only real locations in the group.

<div align="center">
Table 5: Group owner user stories
</div>

#### 2.5. Group Member

|<div align="center">Identifier</div>|<div align="center">Name</div>|<div align="center">Priority</div>|<div align="center">Description</div>|
|-|-|-|-|
|US59|View Group’s Members|Medium|As a group member, I want to be able to view the list of members in the group so that I can see who else is part of the group and connect with other members if needed.
|US60|Post on Group|Medium|As a group member, I want the ability to post content or updates within the group so that I can share information, engage in discussions, and contribute to the group's activities and conversations.
|US61|Leave Group|Medium|As a group member, I want the option to leave the group so that I can discontinue my membership if the group is no longer relevant or if I choose to no longer participate in the group's activities.
|US62|Group Chat|Low|As a user, I want access to a group chat feature so that I can engage in real-time conversations with multiple users within a group.

<div align="center">
Table 6: Group Member user stories
</div>

#### 2.6. Admin

|<div align="center">Identifier</div>|<div align="center">Name</div>|<div align="center">Priority</div>|<div align="center">Description</div>|
|-|-|-|-|
|US63|User Account Administration|High|As an Administrator, I want the ability to search for user accounts, view user details, edit user information, and create new user accounts when necessary, so that efficient management of user data and accounts on the platform is guaranteed.
|US64|Administrator Account Management|Medium|As an Administrator, I want to have my own secure account on the system, so that I can access administrative tools and functions necessary for managing the platform effectively.
|US65|User Account Blocking and Unblocking|Medium|As an Administrator, I want the capability to block or unblock user accounts as needed, so that i can enforce user restrictions or grant access based on specific circumstances or policy violations.
|US66|User Account Deletion|Medium|As an Administrator, I want to be able to delete user accounts when necessary, so that I can ensure that inactive or problematic accounts are removed from the system to maintain platform integrity and security.
|US67|Approve group proposals|Medium|As an Administrator, I want to be able to approve proposals for new countries or cities submitted by authenticated users, so that I can enable the addition of these locations to the platform.
|US68|Remove group|Low|As an Administrator, I want the ability to remove a country or city from the platform, so that I'm allowed to eliminate invalid or inappropriate content.
|US69|User Membership promotion|Low|As an Administrator, I want to be able to promote other user to the status of Admin or Group Owner, so that I can have more human resources taking care of the logistics of the social network.
|US70|Create FAQ's|Medium|As an Administrator, I want to be able to create a FAQ (Frequently Asked Questions) so that I can provide users with a centralized and easily accessible resource to address common queries.
|US71|Turn help request into FAQ|Low|As an Administrator, I want to be able to turn a help request into a FAQ (Frequently Asked Questions) so that I can efficiently address recurring user inquiries and contribute to the continuous improvement of the platform's support system.

<div align="center">
Table 7: Admin user stories
</div>

### 3. Supplementary Requirements

#### 3.1. Business rules

|<div align="center">Identifier</div>|<div align="center">Name</div>|<div align="center">Description</div>|
|-|-|-|
|BR01|Data Anonymization on Account Deletion|Upon account deletion, shared user data (e.g., comments, posts, likes) must be retained within the system. However, this data should be anonymized to remove any personally identifiable information, ensuring the privacy of the user while still maintaining the integrity of shared content.
|BR02|Profile Visibility|User profiles within the system can be configured as either public or private. Private profiles are restricted in visibility and are only accessible to the user's approved friends. Public profiles, on the other hand, are accessible to all users of the platform. This rule governs the visibility settings for user profiles.
|BR03|Users' reaction in their own post| Allows users to engage with their own posts by liking and commenting, fostering self-expression and interaction within the platform.
|BR04|Valid Date Range|Ensures that the exit date is greater than or equal to the entry date, maintaining the integrity of date records and preventing invalid date ranges.

<div align="center">
Table 8: Travellers Business Rules
</div>

#### 3.2. Technical requirements
|<div align="center">Identifier</div>|<div align="center">Name</div>|<div align="center">Description</div>|
|-|-|-|
|<strong>TR01</strong>|<strong>Availability</strong>|<strong>The system is required to maintain an availability rate of 99 percent within each 24-hour period. This ensures that users can reliably access the system and its services.This ensures reliable user access, minimizes downtime, and builds trust, making it crucial for continuous service availability.</strong>
|<strong>TR02</strong>|<strong>Performance</strong>|<strong>The system is required to maintain response times shorter than 2 seconds to ensure that user attention is retained. This optimizes user experience, retains attention, and enhances efficiency, making it essential for user satisfaction and efficient resource utilization.</strong>
|<strong>TR03</strong>|<strong>Robustness</strong>|<strong>The system must be designed and equipped to handle and continue operating seamlessly when runtime errors occur, ensuring uninterrupted service availability. This prevents system crashes, ensures continuous service, safeguards data integrity, and builds user trust, making it vital for system reliability and resilience.</strong>
|TR04|Scalability|The system must be designed to 
handle the expected growth in the number of users and their actions, allowing for efficient scaling of resources as the user base expands.
|TR05|Accessibility|The system is mandated to guarantee accessibility to all users, irrespective of disabilities or web browsers used, ensuring that everyone can access its web pages with ease.
|TR06|Web Application|The Travellers system must be implemented as a web application, utilising dynamic web technologies such as HTML5, JavaScript, CSS3, and PHP. This approach ensures easy access without the need for specific installations, making it accessible from any device with web browsing capabilities.
|TR07|Portability|The server-side components of the system should be platform-independent, functioning seamlessly across various operating systems like Linux and Mac OS. This flexibility allows a wider user base to access and utilize the Travellers system.
|TR08|Database|The system must utilize the PostgreSQL database management system, with a version of 11 or higher.
|TR09|Security|Security is paramount. The system must safeguard information from unauthorized access through robust authentication and verification mechanisms. 
|TR10|Ethics|The system is obligated to adhere to ethical principles in software development. This includes not collecting or sharing personal user details or usage data without explicit acknowledgement and authorization from the data owner.

<div align="center">
Table 9: Travellers Technical Requirements
</div>

#### 3.3. Restrictions
|<div align="center">Identifier</div>|<div align="center">Name</div>|<div align="center">Description</div>|
|-|-|-|
|C01|Deadline|The system should be ready to be used by Christmas to facilitate travel plans for the upcoming summer season.
<div align="center">
Table 10: Travellers Restrictions
</div>

---


## A3: Information Architecture

This document provides an overview of the Travellers' information structure, aiding in user requirement identification and UI design testing through sitemaps and wireframes.


### 1. Sitemap

<div align="center">
  <img src="./uploads/9b001581b8bcc169c4426e9e1e63f60e/sitemap-final.png" />
</div>

<div align="center">Figure 2: Travellers Sitemap</div>

### 2. Wireframes
#### UI07: User Feed Page
![UI07_Feed_Page](uploads/0610d4f6b39d395c384266d3912f4c5d/UI07_Feed_Page.png)

<div align="center">Figure 3: Travellers User Feed Page</div>

1.  Side-bar menu with buttons to reach each page and create a new post
2. Access to user profile
3. Direct access to search feature
4. Zone to interact with Posts (with options to edit/delete for creator/admin)

#### UI08: Profile Page
![UI08_Profile_Page](uploads/9249ba2802791811fab139ef547d83e9/UI08_Profile_Page.png)

<div align="center">Figure 4: Travellers Profile Page</div>

1.  Side-bar menu with buttons to reach each page and create a new post/group
2. Access to groups, followers and following pages, respectively
3. Buttons to access edit profile page and to log out
4. Zone to interact with Posts (with options to edit/delete for creator/admin)


#### UI13: Post Page
![UI13_Post_Image_Page](uploads/35de4ff76e3f76d669396dc87c272835/UI13_Post_Image_Page.png)

<div align="center">Figure 5: Travellers Post Image Page</div>

![UI13_Post_Quote_Page](uploads/0619ac131af326d906702dc19e2f8861/UI13_Post_Quote_Page.png)

<div align="center">Figure 6: Travellers Post Quote Page</div>

1. Side-bar menu with button to reach each page and create a new post
2. Zone to interact with Post (add like and comment)
3. Button for the owner to edit/delete the Post


#### UI16: Group Page
![UI16_Group_Page](uploads/b3b2a12ee246f931a3fc6a3508ca5b9b/UI16_Group_Page.png)

<div align="center">Figure 7: Travellers Group Page</div>

1. Side-bar menu with button to reach each page and create a new post
2. Access to subgroups and visitors (who follow the group) pages, respectively
3. Zone to interact with Posts (with options to edit/delete for creator/admin)
4. Button to edit group (only for users with permission)




---

## Revision history

1. 30/09/2023
- First Delivery Done
2. 18/11/2023
- User Stories US53 and US54 changed priority from High to Medium, since they are not essencial for the vertical prototype
3. 21/12/2023
- User Stories US70, US71, US72, US73, US74, US75, US76 added
- User Story US05 removed because wasn't relevant since the site is easy to manipulate.
- User Story US55 and US44 removed because all groups are open
- User Story US56 removed because, in Travellers' logic, each post imperatively belongs to a group.


|<div align="center">Identifier</div>|<div align="center">Name</div>|<div align="center">Priority</div>|<div align="center">Description</div>|
|-|-|-|-|
|US05|Visit Main Features Page|Medium|As a user, I want to view a list of the main features and functionalities of the system so that I can quickly grasp the capabilities it offers and determine if it meets my needs and expectations.
|US44|Manage Group Invitations|Medium|As a traveller, I want to manage invitations to join groups so that I can accept or decline them as needed, so that I can participate in the groups that align with my interests.
|US55|Add to group|Medium|As a Group Owner, I want to add someone to the group, so that they can access the information and post in the group.
|US56|Remove post from group|Medium|As a Group Owner, I want to remove a post from the group, so that its information is no longer visible for other users.




***
GROUP2346, 30/09/2023

* Francisco Campos, up202108735@up.pt (Editor)
* António Romão, up202108704@up.pt
* Henrique Pinheiro, up202108879@up.pt