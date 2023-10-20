# EBD: Database Specification Component

> Project vision.

## A4: Conceptual Data Model

> Brief presentation of the artifact goals.

### 1. Class diagram
The following UML diagram consists of the modeling of the *Travellers* database, and its respective attributes, associations and restrictions:

![UML_LBAW](uploads/5f379878b72c1d2905bd2054b0edfe0c/UML_LBAW.png)

### 2. Additional Business Rules
 
In the ER Component we defined 4 business rules. After the modeling of the database, these are the other ones we came with:

- **BR05**: Users may only like comments from posts from groups they belong to or from users they follow.

- **BR06**: Users may like posts from groups they belong to, users they follow, or their own posts.

- **BR07**: Users may only post to groups they are members of.

- **BR08**: Users cannot follow themselves.

- **BR09**: Users may comment on posts from public users, their own posts, posts from users they follow, or posts from groups they belong to.

- **BR10**: The owner of a group is automatically a member of that group.

- **BR11**: Users cannot request to follow someone they are already following.

- **BR12**: Users cannot request to follow themselves.

- **BR12**: Users cannot request to join a group they are already a part of.

- **BR14**: Follow requests can only be sent to private profiles.


---


## A5: Relational Schema, validation and schema refinement

> Brief presentation of the artifact goals.

### 1. Relational Schema 

| Relation reference | Relation Compact Notation                        |
| ------------------ | ------------------------------------------------ |
| R01                | user(<ins>id</ins>, username **UK**, name, country, email **UK**, password, profile_photo, profile_private **DF** false, is_deleted **DF** false) |
| R02                | admin(<ins>id</ins>->user)                       |
| R03                | banned(<ins>id</ins>->user)                      |
| R04                | unban_request(<ins>id</ins>, title **NN**, description **NN**, banned_user_id->banned **NN**)|
| R05                | common_help(<ins>id</ins>, title **NN**, description **NN**, user_id->user **NN**) |
| R06                | faq(<ins>id</ins>, answer **NN**, question **UK** **NN**, last_edited **NN** **CK** last_edited <= today, author_id->admin) |
| R07                | report(<ins>id</ins>, description **NN**, evaluater_id->admin **NN**, reporter_id->user **NN**, infractor_id->user **NN**)  |
| R08                | requests(<ins>user1_id</ins>->user, <ins>user2_id</ins>->user) |
| R09                | follows(<ins>user1_id</ins>->user, <ins>user2_id</ins>->user) |
| R10                | blocks(<ins>user1_id</ins>->user, <ins>user2_id</ins>->user) |
| R11                | like_post(<ins>user_id</ins>->user, <ins>post_id</ins>->post)|
| R12                | post(<ins>id</ins>, date **NN** **CK** date <= today, edited **NN** **DF** false, text **NN**, media, author_id->user **NN**, group_id->group **NN**) |
| R13                | tag(<ins>id</ins>, hashtag **NN**)               |
| R14                | post_tag(<ins>post_id</ins>->post, <ins>tag_id</ins>->tag) |
| R15                | message(<ins>id</ins>, time **CK** time <= today, content **NN**, sender_id->user **NN**, receiver_id->user **NN**)  |
| R16                | comment(<ins>id</ins>, text **NN**, date **NN** **CK** date <= today, post_id->post **NN**, author_id->user **NN**) |
| R17                | like_comment(<ins>user_id</ins>->user, <ins>comment_id</ins>->comment) |
| R18                | group(<ins>id</ins>, name **NN**, banner_pic)    |
| R19                | subgroup(<ins>id</ins>->group, group_id->group **NN**)  |
| R20                | owner(<ins>id</ins>->user, group_id->group **NN**)      |
| R21                | member(<ins>id</ins>->user, group_id->group **NN**)     |
| R22                | group_invitation(<ins>id</ins>->user, group_id->group **NN**) |
| R23                | report_notification(<ins>id</ins>, opened **NN** **DF** false, time **NN** **CK** time <= today, admin_id->admin **NN**, user_id->user **NN**, report_id->report **NN**)|
| R24                | common_help_notification(<ins>id</ins>, opened **NN** **DF** false, time **NN** **CK** time <= today, admin_id->admin **NN**, user_id->user **NN**, common_help_id->common_help **NN**) |
| R25                | appeal_notification(<ins>id</ins>, opened **NN** **DF** false, time **NN** **CK** time <= today, admin_id->admin **NN**, user_id->user **NN**, unban_request_id->unban_request **NN**) |
| R26                | group_creation_notification(<ins>id</ins>, opened **NN** **DF** false, time **NN** **CK** time <= today, admin_id->admin **NN**, user_id->user **NN**, group_id->group **NN**)|
| R27                | follow_notification(<ins>id</ins>, opened **NN** **DF** false, time **NN** **CK** time <= today, sender_id->user **NN**, notified_id->user **NN**, notification_type **CK** notification_type **IN** follow_notification_types)                     |
| R28                | new_message_notification(<ins>id</ins>, opened **NN** **DF** false, time **NN** **CK** time <= today, sender_id->user **NN**, notified_id->user **NN**, message_id->message **NN**) |
| R29                | comment_notification(<ins>id</ins>, opened **NN** **DF** false, time **NN** **CK** time <= today, sender_id->user **NN**, notified_id->user **NN**, comment_id->comment **NN**, notification_type **CK** notification_type **IN** comment_notification_types) |
| R30                | post_notification(<ins>id</ins>, opened **NN** **DF** false, time **NN** **CK** time <= today, sender_id->user **NN**, notified_id->user **NN**, post_id->post **NN**, notification_type **CK** notification_type **IN** post_notification_types) |
| R31                | group_notification(<ins>id</ins>, opened **NN** **DF** false, time **NN** **CK** time <= today, sender_id->user **NN**, notified_id->user **NN**, group_id->group **NN**, notification_type **CK** notification_type **IN** group_notification_types) |

**Legend:**
- UK = UNIQUE KEY
- NN = NOT NULL
- DF = DEFAULT
- CK = CHECK.


### 2. Domains

| Domain Name                | Domain Specification                                                     |
| ---------------------------| -------------------------------------------------------------------------|
| today                      | DATE DEFAULT CURRENT_DATE                                                |
| comment_notification_types | ENUM(‘mention_comment’, ‘liked_comment’, ‘new_commentt’, ‘reply_comment’)|
| post_notification_types    | ENUM(‘new_like’, ‘mention_description’)                                  |
| group_notification_types   | ENUM(‘group_invite’, ‘group_join’, ‘group_leave’, ‘group_ban’, ‘group_owner’) |
| follow_notification_types  | ENUM(‘follow_request’, ‘follow_accept’)                                  |

### 3. Schema validation

> To validate the Relational Schema obtained from the Conceptual Model, all functional dependencies are identified and the normalization of all relation schemas is accomplished. Should it be necessary, in case the scheme is not in the Boyce–Codd Normal Form (BCNF), the relational schema is refined using normalization.  

| **TABLE R01**   | User                 |
| --------------  | -------------------  |
| **Keys**        | { id }               |
| **Functional Dependencies:** |         |
| FD0101          | {id} → {email, username, name, country, password, profile_photo, profile_private, is_deleted}   |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R02**   | Admin                |
| --------------  | -------------------  |
| **Keys**        | { id }               |
| **Functional Dependencies:** |         |
| FD0201          | *none*               |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R03**   | Banned               |
| --------------  | -------------------  |
| **Keys**        | { id }               |
| **Functional Dependencies:** |         |
| FD0301          | *none*               |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R04**   | Unban_Request        |
| --------------  | -------------------  |
| **Keys**        | { id }               |
| **Functional Dependencies:** |         |
| FD0401          | {id} → {title, description, banned_user_id} |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R05**   | Common_Help          |
| --------------  | -------------------  |
| **Keys**        | { id }               |
| **Functional Dependencies:** |         |
| FD0501          | {id} → {title, description, user_id} |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R06**   | FAQ                  |
| --------------  | -------------------  |
| **Keys**        | { id }               |
| **Functional Dependencies:** |         |
| FD0601          | {id} → {answer, question, last_edited, author_id} |
| FD0602          | {question} → {id, answer, last_edited, author_id} |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R07**   | Report               |
| --------------  | -------------------  |
| **Keys**        | { id }               |
| **Functional Dependencies:** |         |
| FD0701          | {id} → {description, evaluater_id, reporter_id, infractor_id} |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R08**   | Requests             |
| --------------  | -------------------  |
| **Keys**        | { user1_id, user2_id }|
| **Functional Dependencies:** |         |
| FD0801          | *none*|
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R09**   | Follows              |
| --------------  | -------------------  |
| **Keys**        | { user1_id, user2_id }|
| **Functional Dependencies:** |         |
| FD0901          | *none* |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R10**   | Blocks               |
| --------------  | -------------------  |
| **Keys**        | { user1_id, user2_id }|
| **Functional Dependencies:** |         |
| FD1001          | *none* |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R11**   | Like_Post            |
| --------------  | -------------------  |
| **Keys**        | { user_id, post_id } |
| **Functional Dependencies:** |         |
| FD1101          | **none** |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R12**   | Post                 |
| --------------  | -------------------  |
| **Keys**        | { id }               |
| **Functional Dependencies:** |         |
| FD1201          | {id} → {date, edited, text, media, author_id, group_id} |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R13**   | Tag                  |
| --------------  | -------------------  |
| **Keys**        | { id }               |
| **Functional Dependencies:** |         |
| FD1301          | {id} → {hashtag}       |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R14**   | Post_Tag             |
| --------------  | -------------------  |
| **Keys**        | { post_id, tag_id }  |
| **Functional Dependencies:** |         |
| FD1401          | **none** |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R15**   | Message              |
| --------------  | -------------------  |
| **Keys**        | { id }               |
| **Functional Dependencies:** |         |
| FD1501          | {id} → {time, content, sender_id, receiver_id} |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R16**   | Comment              |
| --------------  | -------------------  |
| **Keys**        | { id }               |
| **Functional Dependencies:** |         |
| FD1601          | {id} → {text, date, post_id, author_id} |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R17**   | Like_Comment         |
| --------------  | -------------------  |
| **Keys**        | { user_id, comment_id } |
| **Functional Dependencies:** |         |
| FD1701          | **none** |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R18**   | Group                |
| --------------  | -------------------  |
| **Keys**        | { id }               |
| **Functional Dependencies:** |         |
| FD1801          | {id} → {name, banner_pic} |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R19**   | Subgroup             |
| --------------  | -------------------  |
| **Keys**        | { id, group_id }     |
| **Functional Dependencies:** |         |
| FD1901          | **none**  |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R20**   | Owner                |
| --------------  | -------------------  |
| **Keys**        | { id, group_id }     |
| **Functional Dependencies:** |         |
| FD2001          | **none**  |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R21**   | Member               |
| --------------  | -------------------  |
| **Keys**        | { id, group_id }     |
| **Functional Dependencies:** |         |
| FD2101          | **none**  |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R22**   | Group_Invitation     |
| --------------  | -------------------  |
| **Keys**        | { id, group_id }     |
| **Functional Dependencies:** |         |
| FD2201          | **none**  |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R23**   | Report_Notification  |
| --------------  | -------------------  |
| **Keys**        | { id }               |
| **Functional Dependencies:** |         |
| FD2301          | id → {opened, time, admin_id, user_id, report_id} |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R24**   | Common_Help_Notification |
| --------------  | -------------------  |
| **Keys**        | { id }               |
| **Functional Dependencies:** |         |
| FD2401          | id → {opened, time, admin_id, user_id, common_help_id} |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R25**   | Appeal_Notification  |
| --------------  | -------------------  |
| **Keys**        | { id }               |
| **Functional Dependencies:** |         |
| FD2501          | id → {opened, time, admin_id, user_id, unban_request_id} |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R26**   | Group_Creation_Notification |
| --------------  | -------------------  |
| **Keys**        | { id }               |
| **Functional Dependencies:** |         |
| FD2601          | id → {opened, time, admin_id, user_id, group_id} |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R27**   | Follow_Notification  |
| --------------  | -------------------  |
| **Keys**        | { id }               |
| **Functional Dependencies:** |         |
| FD2701          | id → {opened, time, sender_id, notified_id, notification_type} |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R28**   | New_Message_Notification |
| --------------  | -------------------  |
| **Keys**        | { id }               |
| **Functional Dependencies:** |         |
| FD2801          | id → {opened, time, sender_id, notified_id, message_id} |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R29**   | Comment_Notification |
| --------------  | -------------------  |
| **Keys**        | { id }               |
| **Functional Dependencies:** |         |
| FD2901          | id → {opened, time, sender_id, notified_id, comment_id, notification_type} |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R30**   | Post_Notification    |
| --------------  | -------------------  |
| **Keys**        | { id }               |
| **Functional Dependencies:** |         |
| FD3001          | id → {opened, time, sender_id, notified_id, post_id, notification_type} |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |

| **TABLE R31**   | Group_Notification   |
| --------------  | -------------------  |
| **Keys**        | { id }               |
| **Functional Dependencies:** |         |
| FD3101          | id → {opened, time, sender_id, notified_id, group_id, notification_type} |
| ...             | ...                  |
| **NORMAL FORM** | BCNF                 |


Since all relations are in the Boyce–Codd Normal Form (BCNF), the relational schema presented above is also in the BCNF and, therefore, the schema does not need to be further normalized.


---


## A6: Indexes, triggers, transactions and database population

> Brief presentation of the artifact goals.

### 1. Database Workload
 
> A study of the predicted system load (database load).
> Estimate of tuples at each relation.

| **Relation reference** | **Relation Name** | **Order of magnitude**        | **Estimated growth** |
| ------------------ | ------------- | ------------------------- | -------- |
| R01                | Table1        | units|dozens|hundreds|etc | order per time |
| R02                | Table2        | units|dozens|hundreds|etc | dozens per month |
| R03                | Table3        | units|dozens|hundreds|etc | hundreds per day |
| R04                | Table4        | units|dozens|hundreds|etc | no growth |


### 2. Proposed Indices

#### 2.1. Performance Indices
 
> Indices proposed to improve performance of the identified queries.

| **Index**           | IDX01                                  |
| ---                 | ---                                    |
| **Relation**        | Relation where the index is applied    |
| **Attribute**       | Attribute where the index is applied   |
| **Type**            | B-tree, Hash, GiST or GIN              |
| **Cardinality**     | Attribute cardinality: low/medium/high |
| **Clustering**      | Clustering of the index                |
| **Justification**   | Justification for the proposed index   |
| `SQL code`                                                  ||


#### 2.2. Full-text Search Indices 

> The system being developed must provide full-text search features supported by PostgreSQL. Thus, it is necessary to specify the fields where full-text search will be available and the associated setup, namely all necessary configurations, indexes definitions and other relevant details.  

| **Index**           | IDX01                                  |
| ---                 | ---                                    |
| **Relation**        | Relation where the index is applied    |
| **Attribute**       | Attribute where the index is applied   |
| **Type**            | B-tree, Hash, GiST or GIN              |
| **Clustering**      | Clustering of the index                |
| **Justification**   | Justification for the proposed index   |
| `SQL code`                                                  ||


### 3. Triggers
 
> User-defined functions and trigger procedures that add control structures to the SQL language or perform complex computations, are identified and described to be trusted by the database server. Every kind of function (SQL functions, Stored procedures, Trigger procedures) can take base types, composite types, or combinations of these as arguments (parameters). In addition, every kind of function can return a base type or a composite type. Functions can also be defined to return sets of base or composite values.  

| **Trigger**      | TRIGGER01                              |
| ---              | ---                                    |
| **Description**  | Trigger description, including reference to the business rules involved |
| `SQL code`                                             ||

### 4. Transactions
 
> Transactions needed to assure the integrity of the data.  

| SQL Reference   | Transaction Name                    |
| --------------- | ----------------------------------- |
| Justification   | Justification for the transaction.  |
| Isolation level | Isolation level of the transaction. |
| `Complete SQL Code`                                   ||


## Annex A. SQL Code

> The database scripts are included in this annex to the EBD component.
> 
> The database creation script and the population script should be presented as separate elements.
> The creation script includes the code necessary to build (and rebuild) the database.
> The population script includes an amount of tuples suitable for testing and with plausible values for the fields of the database.
>
> The complete code of each script must be included in the group's git repository and links added here.

### A.1. Database schema

> The complete database creation must be included here and also as a script in the repository.

### A.2. Database population

> Only a sample of the database population script may be included here, e.g. the first 10 lines. The full script must be available in the repository.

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