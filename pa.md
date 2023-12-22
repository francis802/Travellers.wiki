# PA: Product and Presentation

> Travellers aims to be the global hub where wanderlust meets community. We envision a world where individuals share, connect, and explore together, creating an inclusive space for unforgettable travel experiences.

## A9: Product

Travellers is a project developed by 3 student's for the Curricular Unit of "Laboratório de Base de Dados e Aplicações Web". It's centered around connecting people with one same interest: Travel. In this social network, we aim to empower the users to share their experiences and comment on others adventures, either publicly through posts, or in private with our messaging system.

Tag friends in posts, see all the wonders of countries and cities in the world, and on top of all, feel safe to do so with our active administration team making sure your experience in the website is as smooth and confortable as possible!

### 1. Installation

> Link to the release with the final version of the source code in the group's Git repository. 

Run locally Docker Image:

```sh
$ docker run -it -p 8000:80 --name=lbaw2346 -e DB_DATABASE="lbaw2346" -e DB_SCHEMA="lbaw2346" -e DB_USERNAME="lbaw2346" -e DB_PASSWORD="MlslTMzR" git.fe.up.pt:5050/lbaw/lbaw2324/lbaw2346
``` 

### 2. Usage

> URL to the product: http://lbaw2346.lbaw.fe.up.pt  

#### 2.1. Administration Credentials


|   Email  |           Password          |
| -------- | --------------------------- |
| francisco.campos@gmail.com | p@ssw0rd1 |
| antonio.romao@gmail.com    | p@ssw0rd2 |
| henrique.pinheiro@gmail.com| p@ssw0rd3 |

#### 2.2. User Credentials

| Type          | Email     | Password |
| ------------- | --------- | -------- |
| Group Owner Japan  | josefina@gmail.com     | p@ssw0rd1 |
| Group Owner Brazil | jane.doe@gmail.com     | p@ssw0rd4 |
| Normal User        | sara.sampaio@gmail.com | p@ssw0rd1 |
| Banned User        | hacker.man@hack.hk     | p@ssw0rd5 |

### 3. Application Help

We provided help to our application in a lot of different ways:

Firstly, the most obvious one, we created an Help Form, where the users could go to ask their questions about any difficulty they faced while navigating through our site. 

To avoid a lot of questions being repeated and overwork our staff, we created a section of FAQs, where we could put a question asked by a user, and its corresponding response, in a central hub for everybody to see. If needed, an admin can write his own FAQ, if he feel it's relevant.

Secondly, we tried to follow contextual help principles, so we could guide the user through the site, and previne the usage of the Help Form. To achieve that, we would use pop-up messages to indicate a successful action done by the user (example: user edit, or post share), or a modal to make sure the user understands the action he is going to take (example: delete post, delete user).

Finally, we treated errors to the system with mechanisms similar to the one's stated before, like pop-up messages.

### 4. Input Validation
As server-side input validation we used Illuminate\Http\Request, which provides a "validate" function with different types of validation. This was used to validate the inputs of our forms, such as the login/registration form and profile editing. With image uploading, we used the "error" attribute of the $_FILES array to check if an image was uploaded or not.

Example:
```php	
$request->validate([
                'name' => 'max:255',
                'username' => 'unique:users,username,'.$user->id.'|max:255',
                'email' => 'email|unique:users,email,'.$user->id.'|max:255',
                'country' => 'max:255'
            ]);
```


```php	
!isset($contentFound) && $_FILES["image"]["error"] 
```

For client-side input validation, the "type" attribute was used. It helps define the type of data expected for an input field and can affect client-side validation since modern browsers try to automatically validate fields based on the type provided. We also used the attribute `required` so we could garantee that there was some information in the fiels before sending it to the server. That was specially useful for attributes in the database that were NOT NULL.

### 5. Check Accessibility and Usability

The pdfs below showcase how we evaluate ourselves in terms of accessibility and usability in this project:

- [Accessibility](https://git.fe.up.pt/lbaw/lbaw2324/lbaw2346/-/blob/main/public/pdf/acessibilidade.pdf)
- [Usability](https://git.fe.up.pt/lbaw/lbaw2324/lbaw2346/-/blob/main/public/pdf/usabilidade.pdf)

### 6. HTML & CSS Validation

The following files are the results of 3 pages of HTML and CSS in our website

- [HTML 1](https://git.fe.up.pt/lbaw/lbaw2324/lbaw2346/-/blob/main/public/pdf/html1.pdf)
- [HTML 2](https://git.fe.up.pt/lbaw/lbaw2324/lbaw2346/-/blob/main/public/pdf/html2.pdf)
- [HTML 3](https://git.fe.up.pt/lbaw/lbaw2324/lbaw2346/-/blob/main/public/pdf/html3.pdf)
- [CSS 1](https://git.fe.up.pt/lbaw/lbaw2324/lbaw2346/-/blob/main/public/pdf/css1.pdf)
- [CSS 2](https://git.fe.up.pt/lbaw/lbaw2324/lbaw2346/-/blob/main/public/pdf/css2.pdf)
- [CSS 3](https://git.fe.up.pt/lbaw/lbaw2324/lbaw2346/-/blob/main/public/pdf/css3.pdf)

### 7. Revisions to the Project

After the feedback received on the 3 previous deliveries, we made certain changes to the project, which can be found in the wiki's of the correspondent components.

In EAP, we justified why we decided to remove certain user stories (which didn't align with our vision to this project), but also which user stories we added as well.

Even though the EBP wiki isn't fully updated. The [schema.sql](https://git.fe.up.pt/lbaw/lbaw2324/lbaw2346/-/blob/main/sql/schema.sql) and the [populate.sql](https://git.fe.up.pt/lbaw/lbaw2324/lbaw2346/-/blob/main/sql/populate.sql) have all the information of the final version of the database used in the final delivery. The implemented transactions can be found in the Controller code (they are not in the .sql code).
  


### 8. Implementation Details

#### 8.1. Libraries Used

##### Frameworks
- Bootstrap: Used mainly for aesthetic purposes, and to helped us standardizing the design theme of the Social Network

##### Libraries
- [Pusher](https://pusher.com/): Used for real-time comunication with-in the web application. We used it mainly for two purposes: to receive messages in real time, and to update the notifications in realtime as well


#### 8.2 User Stories


| US Identifier | Name    | Module | Priority                       | Team Members               | State  |
| ------------- | ------- | ------ | ------------------------------ | -------------------------- | ------ |
|  US09         | Registration | M01 | High | **Henrique Pinheiro**  |  100%  |
|  US10         |Log-in | M01| High | **Henrique Pinheiro**  |  100%  |
|  US14         | View my profile | M02 | High | **Henrique Pinheiro** |  100%  |
|  US15         | Edit profile | M02| High | **Henrique Pinheiro** |  100%  |
|  US16         | Exact Match Search | Module A | High | **António Romão** |  100%  |
|  US17         | Full-text Search | Module A | High | **António Romão** |  100%  |
|  US18         | View Public Timeline | M02| High | **António Romão** |  100%  |
|  US19         | View Public Profile | M02 | High | **Henrique Pinheiro** |  100%  |
|  US20         | Search for Public Users | M02 | High | **António Romão** |  100%  |
|  US21         | View Personalized Timeline | M02| High | **António Romão** |  100%  |
|  US22         | View Public Timeline | M02| High | **António Romão** |  100%  |
|  US23         | Create Post | M04 | High | **Francisco Campo** |  100%  |
|  US24         | Edit Post | M04 | High | **Francisco Campo** |  100%  |
|  US25         | Delete Post | M04 | High | **Francisco Campo** |  100%  |
|  US63         | User Account Administration | M03 | High | **Francisco Campo**, Henrique Pinheiro |  100%  |
|  US64         | Administrator Account Management | M03 | Medium | **Francisco Campo** |  100%  |
|  US40         | Comment on Posts | M04 | Medium | **Francisco Campo** |  100%  |
|  US29         | Comments on Own Posts | M04 | Medium | **Francisco Campo** |  100%  |
|  US26         | Edit Comment | M04| Medium | **Francisco Campo** |  100%  |
|  US27         | Delete Comment | M04 | Medium | **Francisco Campo** |  100%  |
|  US41         | React to Post | M04 | Medium | **Francisco Campo** |  100%  |
|  US42         | React to Comment | M04 | Medium | **Francisco Campo** |  100%  |
|  US28         | Likes on Own Post | M04 | Medium | **Francisco Campo** |  100%  |
|  US43         | Create Group | M06 | Medium | **Henrique Pinheiro** |  100%  |
|  US53         | Edit Group Information | M06 | Medium | **Henrique Pinheiro** |  100%  |
|  US54         | Remove member| M06 | Medium | **Henrique Pinheiro** |  100%  |
|  US57         | Give Ownership | M06 | Medium | **Henrique Pinheiro** |  100%  |
|  US59         | View Group’s Members | M06 | Medium | **António Romão** |  100%  |
|  US60         | Post on Group | M04 | Medium | **Henrique Pinheiro** |  100%  |
|  US61         | Leave Group | M06 | Medium | **Henrique Pinheiro** |  100%  |
|  US67         | Approve group proposals | M03 | Medium | **Francisco Campo** |  100%  |
|  US65         | User Account Blocking and Unblocking | M03 | Medium | **Henrique Pinheiro** |  100%  |
|  US66         | User Account Deletion | M03 | Medium | **Francisco Campo** |  100%  |
|  US68         | Remove group | M03 | Low | **Francisco Campo** |  100%  |
|  US32         | Support Profile Picture | M02 | Medium | **Henrique Pinheiro** |  100%  |
|  US69         | User Membership promotion | M03 | Medium | **Francisco Campo** |  100%  |
|  US51         | Appeal for Unblock | M02 | Low | **Francisco Campo** |  100%  |
|  US48         | Tag Friends in Post | M02 | Low | **Francisco Campo** |  100%  |
|  US46         | Report Abuse | M02 | Medium | **Francisco Campo** |  100%  |
|  US45         | Local Tag | M06 | Medium | Francisco Campo, Henrique Pinheiro |  50%  |
|  US39         | Manage Friends | M02 | Medium | **António Romão** |  100%  |
|  US38         | Manage Received Friend Requests | M02 | Medium | **António Romão** |  100%  |
|  US37         | Send Friend Requests | M02 | Medium | **António Romão** |  100%  |
|  US36         | Search for Posts, Comments, Groups and Users | M05 | Medium | **António Romão** |  100%  |
|  US35         | Search Filters | M05 | Medium | **António Romão** |  100%  |
|  US34         | Search over Multiple Attributes | M05 | Medium | **António Romão** |  90%  |
|  US33         | View Personal Notifications | M02 | Medium | **Henrique Pinheiro** |  100%  |
|  US31         | Delete Account | M03 | Medium | **Francisco Campo** |  100%  |
|  US30         | Friend Requests | M02 | Medium | **António Romão** |  100%  |
|  US11         | Password Recovery | M01 | Medium | **António Romão** |  100%  |
|  US08         | Visit Terms and conditions page | M02 | Low | **Henrique Pinheiro** |  100%  |
|  US07         | Responsive Design | M02 | Medium | **Henrique Pinheiro** |  75%  |
|  US06         | Visit FAQ/Help Page | M02 | Medium | **Francisco Campo**, António Romão | 100%  |
|  US04         | Consult About Us | M02 | Medium | **Henrique Pinheiro** |  100%  |
|  US03         | Contextual Help | M02 | Medium | **Francisco Campo** |  80%  |
|  US02         | Contextual Error Messages | M02 | Medium | Francisco Campo, Henrique Pinheiro, António Romão | 80%  |
|  US01         | Placeholders in Help Form | M02 | Medium | Francisco Campo, Henrique Pinheiro, António Romão |  90%  |
|  US58         | Request New Location Creation Notification | M02 | Medium | Francisco Campo, Henrique Pinheiro |  100%  |
|  US70         | Create FAQ's | M03 | Medium | **Francisco Campo** |  100%  |
|  US71         | Turn help request into FAQ | M03 | Medium | **Francisco Campo** |  100%  |
|  US72         | Send Messages | M02 | Medium | **Henrique Pinheiro**, Francisco Campos |  100%  |
|  US73         | Share Post | M02 | Low | **Francisco Campo** |  70%  |
|  US74         | Tag a user in a comment | M02 | Low | **Henrique Pinheiro** |  100%  |
|  US75         | Block user | M02 | Low | **Henrique Pinheiro** |  80%  |
|  US76         | Join Group | M06 | Medium | **Henrique Pinheiro** |  100%  |



---


## A10: Presentation

### 1. Product presentation

Travellers is a project developed by 3 student's for the Curricular Unit of "Laboratório de Base de Dados e Aplicações Web". It's centered around connecting people with one same interest: Travel. In this social network, we aim to empower the users to share their experiences and comment on others adventures, either publicly through posts, or in private with our messaging system.

Tag friends in posts, see all the wonders of countries and cities in the world, and on top of all, feel safe to do so with our active administration team making sure your experience in the website is as smooth and confortable as possible!

> URL to the product: http://lbaw2346.lbaw.fe.up.pt  



### 2. Video presentation

![screenshot](uploads/2ab5465b6be8fb558946eb8450e110b6/screenshot.png)

[Link to Moodle Here](https://moodle2324.up.pt/mod/assign/view.php?id=27585)


---


## Revision history

1. Delivery Done

***
GROUP2346, 21/12/2023

* António Romão, [up202108704@up.pt](mailto:up202108704@up.pt)
* Francisco Campos, [up202108735@up.pt](mailto:up202108735@up.pt) (Editor)
* Henrique Pinheiro, [up202108879@up.pt](mailto:up202108879@up.pt)
