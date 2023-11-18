# EBD: Database Specification Component

> Travellers aims to be the global hub where wanderlust meets community. We envision a world where individuals share, connect, and explore together, creating an inclusive space for unforgettable travel experiences.

## A4: Conceptual Data Model

In this artifact, we developed a class diagram for the social network _Travellers_, to have a more structured and abstract look of the project's database. While doing it, we came with aditional Business Rules, to keep the integrity of the project.

### 1\. Class diagram

The following UML diagram consists of the modeling of the _Travellers_ database, and its respective attributes, associations and restrictions:

![UML_LBAW](uploads/54b79e5a9c755a2066b1e532122bc87f/UML_LBAW.png)

### 2\. Additional Business Rules

In the ER Component we defined 4 business rules. After the modeling of the database, these are the other ones we came with:

- **BR05**: Users may only like a post once.
- **BR06**: Users may only like a comment once.
- **BR07**: Users may only post to groups they are members of.
- **BR08**: Users cannot follow themselves.
- **BR09**: The owner of a group is automatically a member of that group.
- **BR10**: Users cannot request to follow someone they are already following.
- **BR11**: Users cannot request to follow themselves.
- **BR12**: Follow requests can only be sent to private profiles.
- **BR13**: Users cannot be invited to join a group they are already a part of.
- **BR14**: In post, media and text cant both be null.
- **BR15**: When deleting a group it also deletes its subgroups, posts and notifications.
- **BR16**: When deleting a post it also deletes its comments, likes and notifications.
- **BR17**: When deleting a comment it also deletes its likes and notifications.
- **BR18**: Admins will get randomly allocated to admin issues (such as reports, help requests and group creation requests).

---

## A5: Relational Schema, validation and schema refinement

In this artifact, we developed the Relational Schema of _Travellers_, based on the database previously designed in A4. Our team also defined domains for our project, and validated the schema, so we could normalize any redundancy present in the system.

### 1\. Relational Schema

| Relation reference | Relation Compact Notation |
|--------------------|---------------------------|
| R01 | users(<ins>id</ins>, username **UK**, name, country, email **UK**, password, profile_photo, profile_private **DF** false, is_deleted **DF** false) |
| R02 | admin(<ins>id</ins>-\>user) |
| R03 | banned(<ins>id</ins>-\>user) |
| R04 | unban_request(<ins>id</ins>, title **NN**, description **NN**, banned_user_id-\>banned **NN**) |
| R05 | common_help(<ins>id</ins>, title **NN**, description **NN**, user_id-\>user **NN**) |
| R06 | faq(<ins>id</ins>, answer **NN**, question **UK** **NN**, last_edited **NN** **CK** last_edited \<= today, author_id-\>admin) |
| R07 | report(<ins>id</ins>, description **NN**, evaluater_id-\>admin **NN**, reporter_id-\>user **NN**, infractor_id-\>user **NN**) |
| R08 | requests(<ins>user1_id</ins>-\>user, <ins>user2_id</ins>-\>user) |
| R09 | follows(<ins>user1_id</ins>-\>user, <ins>user2_id</ins>-\>user) |
| R10 | blocks(<ins>user1_id</ins>-\>user, <ins>user2_id</ins>-\>user) |
| R11 | like_post(<ins>user_id</ins>-\>user, <ins>post_id</ins>-\>post) |
| R12 | post(<ins>id</ins>, date **NN** **CK** date \<= today, text, media, author_id-\>user **NN**, group_id-\>group **NN**, edited **NN** **DF** false) |
| R13 | tag(<ins>id</ins>, hashtag **NN**) |
| R14 | post_tag(<ins>post_id</ins>-\>post, <ins>tag_id</ins>-\>tag) |
| R15 | message(<ins>id</ins>, time **CK** time \<= today, content **NN**, sender_id-\>user **NN**, receiver_id-\>user **NN**) |
| R16 | comment(<ins>id</ins>, text **NN**, date **NN** **CK** date \<= today, post_id-\>post **NN**, author_id-\>user **NN**) |
| R17 | like_comment(<ins>user_id</ins>-\>user, <ins>comment_id</ins>-\>comment) |
| R18 | groups(<ins>id</ins>, name **NN**, description **NN**, banner_pic) |
| R19 | subgroup(<ins>subgroup_id</ins>-\>group, group_id-\>group **NN**) |
| R20 | owner(<ins>user_id</ins>-\>user, <ins>group_id</ins>-\>group) |
| R21 | members(<ins>user_id</ins>-\>user, <ins>group_id</ins>-\>group) |
| R22 | group_invitation(<ins>user_id</ins>-\>user, <ins>group_id</ins>-\>group) |
| R23 | group_creation(<ins>user_id</ins>-\>user, <ins>group_id</ins>-\>group) |
| R24 | report_notification(<ins>id</ins>, time **NN** **CK** time \<= today, admin_id-\>admin **NN**, user_id-\>user **NN**, report_id-\>report **NN**, opened **NN** **DF** false) |
| R25 | common_help_notification(<ins>id</ins>, time **NN** **CK** time \<= today, admin_id-\>admin **NN**, user_id-\>user **NN**, common_help_id-\>common_help **NN**, opened **NN** **DF** false) |
| R26 | appeal_notification(<ins>id</ins>, time **NN** **CK** time \<= today, admin_id-\>admin **NN**, user_id-\>user **NN**, unban_request_id-\>unban_request **NN**, opened **NN** **DF** false) |
| R27 | group_creation_notification(<ins>id</ins>, time **NN** **CK** time \<= today, admin_id-\>admin **NN**, user_id-\>user **NN**, group_id-\>group **NN**, opened **NN** **DF** false,) |
| R28 | follow_notification(<ins>id</ins>, time **NN** **CK** time \<= today, sender_id-\>user **NN**, notified_id-\>user **NN**, notification_type **CK** notification_type **IN** follow_notification_types, opened **NN** **DF** false) |
| R29 | new_message_notification(<ins>id</ins>, time **NN** **CK** time \<= today, sender_id-\>user **NN**, notified_id-\>user **NN**, message_id-\>message **NN**, opened **NN** **DF** false) |
| R30 | comment_notification(<ins>id</ins>, time **NN** **CK** time \<= today, sender_id-\>user **NN**, notified_id-\>user **NN**, comment_id-\>comment **NN**, notification_type **CK** notification_type **IN** comment_notification_types, opened **NN** **DF** false) |
| R31 | post_notification(<ins>id</ins>, time **NN** **CK** time \<= today, sender_id-\>user **NN**, notified_id-\>user **NN**, post_id-\>post **NN**, notification_type **CK** notification_type **IN** post_notification_types, opened **NN** **DF** false) |
| R32 | group_notification(<ins>id</ins>, time **NN** **CK** time \<= today, sender_id-\>user **NN**, notified_id-\>user **NN**, group_id-\>group **NN**, notification_type **CK** notification_type **IN** group_notification_types, opened **NN** **DF** false) |

**Legend:**

- UK = UNIQUE KEY
- NN = NOT NULL
- DF = DEFAULT
- CK = CHECK.

### 2\. Domains

| Domain Name | Domain Specification |
|-------------|----------------------|
| today | DATE DEFAULT CURRENT_DATE |
| comment_notification_types | ENUM(‘mention_comment’, ‘liked_comment’, ‘new_comment’, ‘reply_comment’) |
| post_notification_types | ENUM(‘new_like’, ‘mention_description’) |
| group_notification_types | ENUM(‘group_invite’, ‘group_join’, ‘group_leave’, ‘group_ban’, ‘group_owner’) |
| follow_notification_types | ENUM(‘follow_request’, ‘follow_accept’) |

### 3\. Schema validation

> To validate the Relational Schema obtained from the Conceptual Model, all functional dependencies are identified and the normalization of all relation schemas is accomplished. Should it be necessary, in case the scheme is not in the Boyce–Codd Normal Form (BCNF), the relational schema is refined using normalization.

| **TABLE R01** | users |
|---------------|-------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD0101 | {id} → {email, username, name, country, password, profile_photo, profile_private, is_deleted} |
| **NORMAL FORM** | BCNF |

| **TABLE R02** | admin |
|---------------|-------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD0201 | _none_ |
| **NORMAL FORM** | BCNF |

| **TABLE R03** | banned |
|---------------|--------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD0301 | _none_ |
| **NORMAL FORM** | BCNF |

| **TABLE R04** | unban_Request |
|---------------|---------------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD0401 | {id} → {title, description, banned_user_id} |
| **NORMAL FORM** | BCNF |

| **TABLE R05** | common_Help |
|---------------|-------------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD0501 | {id} → {title, description, user_id} |
| **NORMAL FORM** | BCNF |

| **TABLE R06** | faq |
|---------------|-----|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD0601 | {id} → {answer, question, last_edited, author_id} |
| FD0602 | {question} → {id, answer, last_edited, author_id} |
| **NORMAL FORM** | BCNF |

| **TABLE R07** | report |
|---------------|--------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD0701 | {id} → {description, evaluater_id, reporter_id, infractor_id} |
| **NORMAL FORM** | BCNF |

| **TABLE R08** | requests |
|---------------|----------|
| **Keys** | { user1_id, user2_id } |
| **Functional Dependencies:** |  |
| FD0801 | _none_ |
| **NORMAL FORM** | BCNF |

| **TABLE R09** | follows |
|---------------|---------|
| **Keys** | { user1_id, user2_id } |
| **Functional Dependencies:** |  |
| FD0901 | _none_ |
| **NORMAL FORM** | BCNF |

| **TABLE R10** | blocks |
|---------------|--------|
| **Keys** | { user1_id, user2_id } |
| **Functional Dependencies:** |  |
| FD1001 | _none_ |
| **NORMAL FORM** | BCNF |

| **TABLE R11** | like_lost |
|---------------|-----------|
| **Keys** | { user_id, post_id } |
| **Functional Dependencies:** |  |
| FD1101 | _none_ |
| **NORMAL FORM** | BCNF |

| **TABLE R12** | post |
|---------------|------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD1201 | {id} → {date, text, media, author_id, group_id, edited} |
| **NORMAL FORM** | BCNF |

| **TABLE R13** | tag |
|---------------|-----|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD1301 | {id} → {hashtag} |
| **NORMAL FORM** | BCNF |

| **TABLE R14** | post_tag |
|---------------|----------|
| **Keys** | { post_id, tag_id } |
| **Functional Dependencies:** |  |
| FD1401 | _none_ |
| **NORMAL FORM** | BCNF |

| **TABLE R15** | message |
|---------------|---------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD1501 | {id} → {time, content, sender_id, receiver_id} |
| **NORMAL FORM** | BCNF |

| **TABLE R16** | comment |
|---------------|---------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD1601 | {id} → {text, date, post_id, author_id} |
| **NORMAL FORM** | BCNF |

| **TABLE R17** | like_comment |
|---------------|--------------|
| **Keys** | { user_id, comment_id } |
| **Functional Dependencies:** |  |
| FD1701 | _none_ |
| **NORMAL FORM** | BCNF |

| **TABLE R18** | groups |
|---------------|--------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD1801 | {id} → {name, description, banner_pic} |
| **NORMAL FORM** | BCNF |

| **TABLE R19** | subgroup |
|---------------|----------|
| **Keys** | { subgroup_id, group_id } |
| **Functional Dependencies:** |  |
| FD1901 | _none_ |
| **NORMAL FORM** | BCNF |

| **TABLE R20** | owner |
|---------------|-------|
| **Keys** | { user_id, group_id } |
| **Functional Dependencies:** |  |
| FD2001 | _none_ |
| **NORMAL FORM** | BCNF |

| **TABLE R21** | members |
|---------------|---------|
| **Keys** | { user_id, group_id } |
| **Functional Dependencies:** |  |
| FD2101 | _none_ |
| **NORMAL FORM** | BCNF |

| **TABLE R22** | group_invitation |
|---------------|------------------|
| **Keys** | { user_id, group_id } |
| **Functional Dependencies:** |  |
| FD2201 | _none_ |
| **NORMAL FORM** | BCNF |

| **TABLE R23** | group_creation |
|---------------|------------------|
| **Keys** | { user_id, group_id } |
| **Functional Dependencies:** |  |
| FD2201 | _none_ |
| **NORMAL FORM** | BCNF |

| **TABLE R24** | report_notification |
|---------------|---------------------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD2301 | {id} → {time, admin_id, user_id, report_id, opened} |
| **NORMAL FORM** | BCNF |

| **TABLE R25** | common_help_notification |
|---------------|--------------------------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD2401 | {id} → {time, admin_id, user_id, common_help_id, opened} |
| **NORMAL FORM** | BCNF |

| **TABLE R26** | appeal_notification |
|---------------|---------------------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD2501 | {id} → {time, admin_id, user_id, unban_request_id, opened} |
| **NORMAL FORM** | BCNF |

| **TABLE R27** | group_creation_notification |
|---------------|-----------------------------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD2601 | {id} → {time, admin_id, user_id, group_id, opened} |
| **NORMAL FORM** | BCNF |

| **TABLE R28** | follow_notification |
|---------------|---------------------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD2701 | {id} → {time, sender_id, notified_id, notification_type, opened} |
| **NORMAL FORM** | BCNF |

| **TABLE R29** | new_message_notification |
|---------------|--------------------------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD2801 | {id} → {time, sender_id, notified_id, message_id, opened} |
| **NORMAL FORM** | BCNF |

| **TABLE R30** | comment_notification |
|---------------|----------------------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD2901 | {id} → {time, sender_id, notified_id, comment_id, notification_type, opened} |
| **NORMAL FORM** | BCNF |

| **TABLE R32** | post_notification |
|---------------|-------------------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD3001 | {id} → {time, sender_id, notified_id, post_id, notification_type, opened} |
| **NORMAL FORM** | BCNF |

| **TABLE R32** | group_notification |
|---------------|--------------------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD3101 | {id} → {time, sender_id, notified_id, group_id, notification_type, opened} |
| **NORMAL FORM** | BCNF |

Since all relations are in the Boyce–Codd Normal Form (BCNF), the relational schema presented above is also in the BCNF and, therefore, the schema does not need to be further normalized.

---

## A6: Indexes, triggers, transactions and database population

In this artifact, we estimated the database workload present on _Travellers_, so we could be aware of which aspects should be optimized and define Indeces for our project. To keep data integrity within the project, we also defined Triggers and Transactions, and provided a justification for their use in the social network.

### 1\. Database Workload

> A study of the predicted system load (database load). Estimate of tuples at each relation.

<table>
<tr>
<td>Identifier</td>
<td>Relation Name</td>
<td>Order of magnitude</td>
<td>Estimated growth</td>
</tr>
<tr>
<td>RS01</td>
<td>users</td>
<td>10 k</td>
<td>10</td>
</tr>
<tr>
<td>RS02</td>
<td>admin</td>
<td>10</td>
<td>1</td>
</tr>
<tr>
<td>RS03</td>
<td>banned</td>
<td>100</td>
<td>10</td>
</tr>
<tr>
<td>RS04</td>
<td>unban_request</td>
<td>100</td>
<td>10</td>
</tr>
<tr>
<td>RS05</td>
<td>common_help</td>
<td>100</td>
<td>100</td>
</tr>
<tr>
<td>RS06</td>
<td>faq</td>
<td>10</td>
<td>10</td>
</tr>
<tr>
<td>RS07</td>
<td>report</td>
<td>10</td>
<td>10</td>
</tr>
<tr>
<td>RS08</td>
<td>requests</td>
<td>10</td>
<td>10</td>
</tr>
<tr>
<td>RS09</td>
<td>follows</td>
<td>10</td>
<td>10</td>
</tr>
<tr>
<td>RS10</td>
<td>blocks</td>
<td>100</td>
<td>10</td>
</tr>
<tr>
<td>RS11</td>
<td>like_post</td>
<td>1k</td>
<td>1k</td>
</tr>
<tr>
<td>RS12</td>
<td>post</td>
<td>10k</td>
<td>1k</td>
</tr>
<tr>
<td>RS13</td>
<td>tag</td>
<td>100</td>
<td>10</td>
</tr>
<tr>
<td>RS14</td>
<td>post_tag</td>
<td>1k</td>
<td>10</td>
</tr>
<tr>
<td>RS15</td>
<td>message</td>
<td>100k</td>
<td>1k</td>
</tr>
<tr>
<td>

</td>
<td>

</td>
<td>

</td>
<td>

</td>
</tr>
<tr>
<td>RS16</td>
<td>comment</td>
<td>10k</td>
<td>1k</td>
</tr>
<tr>
<td>RS17</td>
<td>like_coment</td>
<td>1k</td>
<td>1k</td>
</tr>
<tr>
<td>RS18</td>
<td>groups</td>
<td>1k</td>
<td>10</td>
</tr>
<tr>
<td>RS19</td>
<td>subgroup</td>
<td>1k</td>
<td>10</td>
</tr>
<tr>
<td>RS20</td>
<td>owner</td>
<td>100</td>
<td>10</td>
</tr>
<tr>
<td>RS21</td>
<td>members</td>
<td>10k</td>
<td>100</td>
</tr>
<tr>
<td>RS22</td>
<td>group_invitation</td>
<td>10</td>
<td>10</td>
</tr>
<tr>
<td>RS23</td>
<td>report_notification</td>
<td>10</td>
<td>10</td>
</tr>
<tr>
<td>RS24</td>
<td>common_help_notification</td>
<td>10</td>
<td>10</td>
</tr>
<tr>
<td>RS25</td>
<td>apeal_notification</td>
<td>10</td>
<td>10</td>
</tr>
<tr>
<td>RS26</td>
<td>group_creation_notification</td>
<td>1k</td>
<td>10</td>
</tr>
<tr>
<td>RS27</td>
<td>follow_notification</td>
<td>100</td>
<td>10</td>
</tr>
<tr>
<td>RS28</td>
<td>new_message_notification</td>
<td>100k</td>
<td>1k</td>
</tr>
<tr>
<td>RS29</td>
<td>comment_notification</td>
<td>1k</td>
<td>100</td>
</tr>
<tr>
<td>RS30</td>
<td>post_notification</td>
<td>1k</td>
<td>100</td>
</tr>
<tr>
<td>RS31</td>
<td>group_notification</td>
<td>1k</td>
<td>100</td>
</tr>
</table>

Table X: Travellers workload

### 2\. Proposed Indices

#### 2.1. Performance Indices

> Indices proposed to improve performance of the identified queries.

| **Index** | IDX01 |
|-----------|-------|
| **Relation** | post |
| **Attribute** | author |
| **Type** | Hash |
| **Cardinality** | medium |
| **Clustering** | No |
| **Justification** | Posts are the main object in a social network and therefore their table will be quite large. So, for each post it is frequent to search for the author, done by exact match in those ids. The update frequency is extremely rare and cardinality is medium so it's a good candidate for hash tables. |
| **SQL code** | `CREATE INDEX post_author_id ON post USING hash (author_id);` |

| **Index** | IDX02 |
|-----------|-------|
| **Relation** | post |
| **Attribute** | group |
| **Type** | Hash |
| **Cardinality** | medium |
| **Clustering** | No |
| **Justification** | Our social network is based on groups, and a post can only exist if it is associated with one.Therefore, for each post is frequent and needed search for the author, done by exact match in those ids.The update frequency is low and cardinality is medium so it's a good candidate for hash tables. |
| **SQL code** | `CREATE INDEX post_group_id ON post USING hash (group_id);` |

| **Index** | IDX03 |
|-----------|-------|
| **Relation** | post_notification |
| **Attribute** | notified_id |
| **Type** | Hash |
| **Cardinality** | medium |
| **Clustering** | No |
| **Justification** | This table is expected to be large and several queries related to this kind of notifications need to frequently find out the user notified, done by exact match of user id and this attribute.The update frequency is low and cardinality is medium so it's a good candidate for hash tables. |
| **SQL code** | `CREATE INDEX post_notified_id ON members USING hash (notified_id);` |

#### 2.2. Full-text Search Indices

> The system being developed must provide full-text search features supported by PostgreSQL. Thus, it is necessary to specify the fields where full-text search will be available and the associated setup, namely all necessary configurations, indexes definitions and other relevant details.

<table>
<tr>
<td>

<div>

<div>

<div>

<div>

<div>

<div>

<div>Index</div>
</div>
</div>
</div>
</div>
</div>
</div></td>
<td>

<div>

<div>

<div>

<div>

<div>

<div>

<div>IDX04</div>
</div>
</div>
</div>
</div>
</div>
</div></td>
</tr>
<tr>
<td>

<div>

<div>

<div>

<div>

<div>

<div>

<div>Index relation</div>
</div>
</div>
</div>
</div>
</div>
</div></td>
<td>users</td>
</tr>
<tr>
<td>

<div>

<div>

<div>

<div>

<div>

<div>

<div>Index attributes</div>
</div>
</div>
</div>
</div>
</div>
</div></td>
<td>

<div>name, username</div></td>
</tr>
<tr>
<td>

<div>

<div>

<div>

<div>

<div>

<div>

<div>Index type</div>
</div>
</div>
</div>
</div>
</div>
</div></td>
<td>

<div>

<div>

<div>GIN</div>
</div>
</div></td>
</tr>
<tr>
<td>

<div>

<div>

<div>

<div>

<div>

<div>

<div>Clustering</div>
</div>
</div>
</div>
</div>
</div>
</div></td>
<td>

<div>

<div>

<div>

<div>

<div>No</div>
</div>
</div>
</div>
</div></td>
</tr>
<tr>
<td>

<div>

<div>

<div>

<div>

<div>

<div>

<div>Justification</div>
</div>
</div>
</div>
</div>
</div>
</div></td>
<td>

<span dir="">To provide full-text search feature to look for users based on maching names or usernames.The type of this index is GIN because no frequent changes are expected in these fields.</span>
</td>
</tr>
<tr>
<td>

<div>

<div>

<div>

<div>

<div>

<div>

<div>SQL code</div>
</div>
</div>
</div>
</div>
</div>
</div></td>
<td>

\-- Add column to users to store computed ts_vectors.

ALTER TABLE users

ADD COLUMN tsvectors TSVECTOR;

\-- Create a function to automatically update ts_vectors.

CREATE FUNCTION users_search_update() RETURNS TRIGGER AS $$

BEGIN

IF TG_OP = 'INSERT' THEN

NEW.tsvectors = (

setweight(to_tsvector('portuguese', NEW.username), 'A') ||

setweight(to_tsvector('portuguese', NEW.name), 'B')

);

END IF;

IF TG_OP = 'UPDATE' THEN

IF (NEW.username \<\> OLD.username OR NEW.name \<\> OLD.name) THEN

NEW.tsvectors = (

setweight(to_tsvector('portuguese', NEW.username), 'A') ||

setweight(to_tsvector('portuguese', NEW.name), 'B')

);

END IF;

END IF;

RETURN NEW;

END $$

LANGUAGE plpgsql;

\-- Create a trigger before insert or update on users

CREATE TRIGGER users_search_update

BEFORE INSERT OR UPDATE ON users

FOR EACH ROW

EXECUTE PROCEDURE users_search_update();

\-- Create a GIN index for ts_vectors.

CREATE INDEX search_users ON users USING GIN (tsvectors);
</td>
</tr>
</table>

<table>
<tr>
<td>

<div>

<div>

<div>

<div>

<div>

<div>Index</div>
</div>
</div>
</div>
</div>
</div></td>
<td>

<div>

<div>

<div>

<div>

<div>

<div>IDX05</div>
</div>
</div>
</div>
</div>
</div></td>
</tr>
<tr>
<td>

<div>

<div>

<div>

<div>

<div>

<div>Index relation</div>
</div>
</div>
</div>
</div>
</div></td>
<td>post</td>
</tr>
<tr>
<td>

<div>

<div>

<div>

<div>

<div>

<div>Index attributes</div>
</div>
</div>
</div>
</div>
</div></td>
<td>text</td>
</tr>
<tr>
<td>

<div>

<div>

<div>

<div>

<div>

<div>Index type</div>
</div>
</div>
</div>
</div>
</div></td>
<td>

<div>

<div>GIN</div>
</div></td>
</tr>
<tr>
<td>

<div>

<div>

<div>

<div>

<div>

<div>Clustering</div>
</div>
</div>
</div>
</div>
</div></td>
<td>

<div>

<div>

<div>

<div>No</div>
</div>
</div>
</div></td>
</tr>
<tr>
<td>

<div>

<div>

<div>

<div>

<div>

<div>Justification</div>
</div>
</div>
</div>
</div>
</div></td>
<td>

<div>

<span dir="">To provide full-text search feature to look for posts based on maching texts.The type of this index is GIN because no changes are expected in these fields.</span>

</div></td>
</tr>
<tr>
<td>

<div>

<div>

<div>

<div>

<div>

<div>SQL code</div>
</div>
</div>
</div>
</div>
</div></td>
<td>

\-- Add column to post to store computed ts_vectors.

ALTER TABLE post

ADD COLUMN tsvectors TSVECTOR;

\-- Create a function to automatically update ts_vectors.

CREATE FUNCTION post_search_update() RETURNS TRIGGER AS $$

BEGIN

IF TG_OP = 'INSERT' THEN

NEW.tsvectors = to_tsvector('portuguese', NEW.text);

END IF;

IF TG_OP = 'UPDATE' THEN

IF (NEW.text \<\> OLD.text) THEN

NEW.tsvectors = to_tsvector('portuguese', NEW.text);

END IF;

END IF;

RETURN NEW;

END $$

LANGUAGE plpgsql;

\-- Create a trigger before insert or update on post

CREATE TRIGGER post_search_update

BEFORE INSERT OR UPDATE ON post

FOR EACH ROW

EXECUTE PROCEDURE post_search_update();

\-- Create a GIN index for ts_vectors.

CREATE INDEX search_post ON post USING GIN (tsvectors);
</td>
</tr>
</table>

<table>
<tr>
<td>

<div>

<div>

<div>

<div>

<div>

<div>Index</div>
</div>
</div>
</div>
</div>
</div></td>
<td>

<div>

<div>

<div>

<div>

<div>

<div>IDX06</div>
</div>
</div>
</div>
</div>
</div></td>
</tr>
<tr>
<td>

<div>

<div>

<div>

<div>

<div>

<div>Index relation</div>
</div>
</div>
</div>
</div>
</div></td>
<td>groups</td>
</tr>
<tr>
<td>

<div>

<div>

<div>

<div>

<div>

<div>Index attributes</div>
</div>
</div>
</div>
</div>
</div></td>
<td>name</td>
</tr>
<tr>
<td>

<div>

<div>

<div>

<div>

<div>

<div>Index type</div>
</div>
</div>
</div>
</div>
</div></td>
<td>

<div>

<div>GIN</div>
</div></td>
</tr>
<tr>
<td>

<div>

<div>

<div>

<div>

<div>

<div>Clustering</div>
</div>
</div>
</div>
</div>
</div></td>
<td>

<div>

<div>

<div>

<div>No</div>
</div>
</div>
</div></td>
</tr>
<tr>
<td>

<div>

<div>

<div>

<div>

<div>

<div>Justification</div>
</div>
</div>
</div>
</div>
</div></td>
<td>

<div>

<span dir="">To provide full-text search feature to look for groups based on maching name. The type of this index is GIN because no changes are expected in these fields..</span>

</div></td>
</tr>
<tr>
<td>

<div>

<div>

<div>

<div>

<div>

<div>SQL code</div>
</div>
</div>
</div>
</div>
</div></td>
<td>

\-- Add column to post to store computed ts_vectors.

ALTER TABLE groups

ADD COLUMN tsvectors TSVECTOR;

\-- Create a function to automatically update ts_vectors.

CREATE FUNCTION groups_search_update() RETURNS TRIGGER AS $$

BEGIN

IF TG_OP = 'INSERT' THEN

NEW.tsvectors = to_tsvector('portuguese', NEW.name);

END IF;

IF TG_OP = 'UPDATE' THEN

IF (NEW.name \<\> OLD.name) THEN

NEW.tsvectors = to_tsvector('portuguese', NEW.name);

END IF;

END IF;

RETURN NEW;

END $$

LANGUAGE plpgsql;

\-- Create a trigger before insert or update on groups

CREATE TRIGGER groups_search_update

BEFORE INSERT OR UPDATE ON groups

FOR EACH ROW

EXECUTE PROCEDURE groups_search_update();

\-- Create a GIN index for ts_vectors.

CREATE INDEX search_groups ON groups USING GIN (tsvectors);
</td>
</tr>
</table>

<table>
<tr>
<td>

<div>

<div>

<div>

<div>

<div>

<div>Index</div>
</div>
</div>
</div>
</div>
</div></td>
<td>

<div>

<div>

<div>

<div>

<div>

<div>IDX07</div>
</div>
</div>
</div>
</div>
</div></td>
</tr>
<tr>
<td>

<div>

<div>

<div>

<div>

<div>

<div>Index relation</div>
</div>
</div>
</div>
</div>
</div></td>
<td>tag</td>
</tr>
<tr>
<td>

<div>

<div>

<div>

<div>

<div>

<div>Index attributes</div>
</div>
</div>
</div>
</div>
</div></td>
<td>hashtag</td>
</tr>
<tr>
<td>

<div>

<div>

<div>

<div>

<div>

<div>Index type</div>
</div>
</div>
</div>
</div>
</div></td>
<td>

<div>

<div>GIN</div>
</div></td>
</tr>
<tr>
<td>

<div>

<div>

<div>

<div>

<div>

<div>Clustering</div>
</div>
</div>
</div>
</div>
</div></td>
<td>

<div>

<div>

<div>

<div>No</div>
</div>
</div>
</div></td>
</tr>
<tr>
<td>

<div>

<div>

<div>

<div>

<div>

<div>Justification</div>
</div>
</div>
</div>
</div>
</div></td>
<td>

<div>

<span dir="">To provide full-text search feature to look for tags based on maching hashtags.The type of this index is GIN because no changes are expected in these fields.</span>

</div></td>
</tr>
<tr>
<td>

<div>

<div>

<div>

<div>

<div>

<div>SQL code</div>
</div>
</div>
</div>
</div>
</div></td>
<td>

<div>

\-- Add column to post to store computed ts_vectors.

ALTER TABLE tag

ADD COLUMN tsvectors TSVECTOR;

\-- Create a function to automatically update ts_vectors.

CREATE FUNCTION tag_search_update() RETURNS TRIGGER AS $$

BEGIN

IF TG_OP = 'INSERT' THEN

NEW.tsvectors = to_tsvector('portuguese', NEW.hashtag);

END IF;

IF TG_OP = 'UPDATE' THEN

IF (NEW.hashtag \<\> OLD.hashtag) THEN

NEW.tsvectors = to_tsvector('portuguese', NEW.hashtag);

END IF;

END IF;

RETURN NEW;

END $$

LANGUAGE plpgsql;

\-- Create a trigger before insert or update on tag

CREATE TRIGGER tag_search_update

BEFORE INSERT OR UPDATE ON tag

FOR EACH ROW

EXECUTE PROCEDURE tag_search_update();

\-- Create a GIN index for ts_vectors.

CREATE INDEX search_tag ON tag USING GIN (tsvectors);

</div></td>
</tr>
</table>

### 3\. Triggers

> User-defined functions and trigger procedures that add control structures to the SQL language or perform complex computations, are identified and described to be trusted by the database server. Every kind of function (SQL functions, Stored procedures, Trigger procedures) can take base types, composite types, or combinations of these as arguments (parameters). In addition, every kind of function can return a base type or a composite type. Functions can also be defined to return sets of base or composite values.

<table>
<tr>
<th>

**Trigger**
</th>
<th>TRIGGER01</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>Users may only like a post once (BR05)</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

`CREATE FUNCTION verify_post_likes() RETURNS TRIGGER AS

\$BODY\$

BEGIN

IF EXISTS (SELECT \* FROM like_post WHERE NEW.user_id = user_id AND NEW.post_id = post_id) THEN

RAISE EXCEPTION "Users may only like a post once";

END IF;

RETURN NEW;

END

\$BODY\$

LANGUAGE plpgsql;

CREATE TRIGGER verify_post_likes

BEFORE INSERT OR UPDATE ON like_post

FOR EACH ROW

EXECUTE PROCEDURE verify_post_likes();`
</td>
</tr>
</table>

<table>
<tr>
<th>

**Trigger**
</th>
<th>TRIGGER02</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>Users may only like a comment once (BR06)</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

CREATE FUNCTION verify_comment_likes() RETURNS TRIGGER AS

\$BODY\$

BEGIN

IF EXISTS (SELECT \* FROM like_comment WHERE NEW.user_id = user_id AND NEW.comment_id = comment_id) THEN

RAISE EXCEPTION "Users may only like a comment once";

END IF;

RETURN NEW;

END

\$BODY\$

LANGUAGE plpgsql;

CREATE TRIGGER verify_comment_likes

BEFORE INSERT OR UPDATE ON like_comment

FOR EACH ROW

EXECUTE PROCEDURE verify_comment_likes();
</td>
</tr>
</table>

<table>
<tr>
<th>

**Trigger**
</th>
<th>TRIGGER03</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>Users may only post to groups they are members of (BR07)</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

CREATE FUNCTION verify_group_post() RETURNS TRIGGER AS

\$BODY\$

BEGIN

IF NOT EXISTS (SELECT \* FROM members WHERE NEW.author_id = user_id AND NEW.group_id = group_id)

AND NEW.group_id IS NOT NULL THEN

RAISE EXCEPTION "Users may only post to groups they are members of";

END IF;

RETURN NEW;

END

\$BODY\$

LANGUAGE plpgsql;

CREATE TRIGGER verify_group_post

BEFORE INSERT OR UPDATE ON post

FOR EACH ROW

EXECUTE PROCEDURE verify_group_post();
</td>
</tr>
</table>

<table>
<tr>
<th>

**Trigger**
</th>
<th>TRIGGER04</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>Users cannot follow themselves (BR08)</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

CREATE FUNCTION verify_self_follow() RETURNS TRIGGER AS

\$BODY\$

BEGIN

IF NEW.user1_id = NEW.user2_id THEN

RAISE EXCEPTION "Users cannot follow themselves";

END IF;

RETURN NEW;

END

\$BODY\$

LANGUAGE plpgsql;

CREATE TRIGGER verify_self_follow

BEFORE INSERT OR UPDATE ON follows

FOR EACH ROW

EXECUTE PROCEDURE verify_self_follow();
</td>
</tr>
</table>

<table>
<tr>
<th>

**Trigger**
</th>
<th>TRIGGER05</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>The owner of a group is automatically a member of that group (BR09)</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

CREATE FUNCTION group_owner() RETURNS TRIGGER AS

\$BODY\$

BEGIN

INSERT INTO members (user_id, group_id) VALUES (NEW.user_id, NEW.group_id)

RETURN NEW;

END

\$BODY\$

LANGUAGE plpgsql;

CREATE TRIGGER group_owner

AFTER INSERT ON owner

FOR EACH ROW

EXECUTE PROCEDURE group_owner;
</td>
</tr>
</table>

<table>
<tr>
<th>

**Trigger**
</th>
<th>TRIGGER06</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>Users cannot request to follow someone they are already following (BR10)</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

CREATE FUNCTION verify_follow_request() RETURNS TRIGGER AS

\$BODY\$

BEGIN

IF EXISTS

(SELECT \* FROM follows WHERE NEW.user1_id = user1_id AND NEW.user2_id = user2_id) THEN

RAISE EXCEPTION "Users cannot request to follow someone they are already following";

END IF;

RETURN NEW;

END

\$BODY\$

LANGUAGE plpgsql;

CREATE TRIGGER verify_follow_request

BEFORE INSERT ON requests

FOR EACH ROW

EXECUTE PROCEDURE verify_follow_request();
</td>
</tr>
</table>

<table>
<tr>
<th>

**Trigger**
</th>
<th>TRIGGER07</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>Users cannot request to follow themselves (BR11)</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

CREATE FUNCTION verify_self_follow_request() RETURNS TRIGGER AS

\$BODY\$

BEGIN

IF NEW.user1_id = NEW.user2_id THEN

RAISE EXCEPTION "Users cannot request to follow themselves";

END IF;

RETURN NEW;

END

\$BODY\$

LANGUAGE plpgsql;

CREATE TRIGGER verify_self_follow_request

BEFORE INSERT OR UPDATE ON requests

FOR EACH ROW

EXECUTE PROCEDURE verify_self_follow_request();
</td>
</tr>
</table>

<table>
<tr>
<th>

**Trigger**
</th>
<th>TRIGGER08</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>Follow requests can only be sent to private profiles (BR12)</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

CREATE FUNCTION verify_priv_follow_request() RETURNS TRIGGER AS

\$BODY\$

BEGIN

IF EXISTS

(SELECT \* FROM users WHERE NEW.user2_id = id AND profile_private = false) THEN

RAISE EXCEPTION "Follow requests can only be sent to private profiles";

END IF;

RETURN NEW;

END

\$BODY\$

LANGUAGE plpgsql;

CREATE TRIGGER verify_follow_request

BEFORE INSERT OR UPDATE ON requests

FOR EACH ROW

EXECUTE PROCEDURE verify_priv_follow_request();
</td>
</tr>
</table>

<table>
<tr>
<th>

**Trigger**
</th>
<th>TRIGGER09</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>Users cannot be invited to join a group they are already a part of (BR13)</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

CREATE FUNCTION verify_group_invite() RETURNS TRIGGER AS

\$BODY\$

BEGIN

IF EXISTS

(SELECT \* FROM members WHERE NEW.user_id = user_id AND NEW.group_id = group_id) THEN

RAISE EXCEPTION "Users cannot be invited to join a group they are already a part of";

END IF;

RETURN NEW;

END

\$BODY\$

LANGUAGE plpgsql;

CREATE TRIGGER verify_group_invite

BEFORE INSERT ON group_invitation

FOR EACH ROW

EXECUTE PROCEDURE verify_group_invite();
</td>
</tr>
</table>

<table>
<tr>
<th>

**Trigger**
</th>
<th>TRIGGER10</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>When deleting a group it also deletes its subgroups, posts and notifications (BR15)</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

CREATE FUNCTION delete_group() RETURNS TRIGGER AS

\$BODY\$

BEGIN

DELETE FROM subgroup WHERE OLD.id = subgroup.group_id;

DELETE FROM post WHERE OLD.id = post.group_id;

DELETE FROM group_invitation WHERE OLD.id = group_invitation.group_id;

DELETE FROM group_notification WHERE OLD.id = group_notification.group_id;

RETURN OLD;

END

\$BODY\$

LANGUAGE plpgsql;

CREATE TRIGGER delete_group

BEFORE DELETE ON groups

FOR EACH ROW

EXECUTE PROCEDURE delete_group();
</td>
</tr>
</table>

<table>
<tr>
<th>

**Trigger**
</th>
<th>TRIGGER11</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>When deleting a post it also deletes its comments, likes and notifications (BR16)</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

<br>
```sql
CREATE FUNCTION delete_post() RETURNS TRIGGER AS

\$BODY\$

BEGIN

DELETE FROM comments WHERE OLD.id = comments.post_id;

DELETE FROM like_post WHERE OLD.id = like_post.post_id;

DELETE FROM post_notification WHERE OLD.id = post_notification.post_id;

RETURN OLD;

END

\$BODY\$

LANGUAGE plpgsql;

CREATE TRIGGER delete_post

BEFORE DELETE ON post

FOR EACH ROW

EXECUTE PROCEDURE delete_post();
```
</td>
</tr>
</table>

<table>
<tr>
<th>

**Trigger**
</th>
<th>TRIGGER12</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>When deleting a comment it also deletes its likes and notifications (BR17)</td>
</tr>
<tr>
<td>

`SQL code`
</td>
<td>

CREATE FUNCTION delete_comment() RETURNS TRIGGER AS

\$BODY\$

BEGIN

DELETE FROM like_comment WHERE OLD.id = like_comment.comment_id;

DELETE FROM comment_notification WHERE OLD.id = comment_notification.comment_id;

RETURN OLD;

END

\$BODY\$

LANGUAGE plpgsql;

CREATE TRIGGER delete_comment

BEFORE DELETE ON comments

FOR EACH ROW

EXECUTE PROCEDURE delete_comment();
</td>
</tr>
</table>

### 4\. Transactions

> Transactions needed to assure the integrity of the data.

| SQL Reference | Transaction Name |
|---------------|------------------|
| Justification | Justification for the transaction. |
| Isolation level | Isolation level of the transaction. |
| `Complete SQL Code` |  |

## Annex A. SQL Code

> The database scripts are included in this annex to the EBD component.
>
> The database creation script and the population script should be presented as separate elements. The creation script includes the code necessary to build (and rebuild) the database. The population script includes an amount of tuples suitable for testing and with plausible values for the fields of the database.
>
> The complete code of each script must be included in the group's git repository and links added here.

### A.1. Database schema

> The complete database creation must be included here and also as a script in the repository.

### A.2. Database population

```sql
INSERT INTO users (username, name, country, email, password, profile_photo, profile_private)
VALUES
    ('francisco.campos03', 'Francisco Campos', 'Portugal', 'francisco.campos@gmail.com', '$2y$10$53jvyZTBMRAkoN/KdkA1s.n.QZ.zTXK6406l5ZmGUSslsEH07WkuS', 'https://picsum.photos/1000', true),
    ('antonio.romao03', 'António Romão', 'Portugal', 'antonio.romao@gmail.com', '$2y$10$EpgSBve6Nc.Q.PepTjNp8uJUEyZQjnVfmIlLDHR9LGDZC8/VHWPl.', 'https://picsum.photos/1000', true),
    ('henrique.pinheiro03', 'Henrique Pinheiro', 'Portugal', 'henrique.pinheiro@gmail.com', '$2y$10$/zHdv.sEpPASgf6nXgObI.c.dleL0jqzAEVANmzB.GjFvjvPQ5kYO', 'https://picsum.photos/1000', true),
    ('jane-doe2346', 'Jane Doe', 'United States', 'jane.doe@gmail.com', '$2y$10$8dw4v6YscmyD6MG4Jf92BeOpi299ULr/Z57FCjhH6GrCWwhPb8Y7a', 'https://picsum.photos/1000', true),
    ('hackerman', 'Hackerman', 'India', 'hacker.man@hack.hk', '$2y$10$xRQgfBx4DIkNk.Y6R4qOPuACJ8MTOm7I1VTPkF9K5Rh85tMRa7x0.', 'https://picsum.photos/1000', true);

INSERT INTO admin (user_id)
VALUES
    (1),
    (2),
    (3);
```

---

## Revision history

Changes made to the first submission:

1. 21/10/2023
- First Delivery Done
2. 18/11/2023
- Changed populate.sql so that user passwords are hashed

---

GROUP2346, 21/10/2023

* Francisco Campos, up202108735@fe.up.pt (Editor)
* José Henrique Pinheiro, up202108879@fe.up.pt
* António Romão, up202108704@fe.up.pt
* Rui Teixeira, email