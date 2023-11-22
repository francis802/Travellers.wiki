# EBD: Database Specification Component

> Travellers aims to be the global hub where wanderlust meets community. We envision a world where individuals share, connect, and explore together, creating an inclusive space for unforgettable travel experiences.

## A4: Conceptual Data Model

In this artifact, we developed a class diagram for the social network _Travellers_, to have a more structured and abstract look of the project's database. While doing it, we came with aditional Business Rules, to keep the integrity of the project.

### 1\. Class diagram

The following UML diagram consists of the modeling of the _Travellers_ database, and its respective attributes, associations and restrictions:

![Travellers_Final_UML](uploads/68a30af58349698280dba66479ed92d2/Travellers_Final_UML.png)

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
| R01 | users(<ins>id</ins>, username **UK**, name, email **UK**, password, profile_photo, profile_private **DF** false, is_deleted **DF** false, country_id-\>country **NN**) |
| R02 | admin(<ins>id</ins>-\>user) |
| R03 | banned(<ins>id</ins>-\>user, ban_date **NN** **CK** ban_date <= today) |
| R04 | unban_request(<ins>id</ins>, title **NN**, description **NN**, date **NN** **CK** ban_date <= today, accept_appeal **DF** null, banned_user_id-\>banned **NN**) |
| R05 | common_help(<ins>id</ins>, title **NN**, description **NN**, date **NN** **CK** ban_date <= today, user_id-\>user **NN**) |
| R06 | faq(<ins>id</ins>, answer **NN**, question **UK** **NN**, last_edited **NN** **CK** last_edited \<= today, author_id-\>admin) |
| R07 | report(<ins>id</ins>, description **NN**, evaluater_id-\>admin **NN**, reporter_id-\>user **NN**, infractor_id-\>user **NN**, date **NN** **CK** ban_date <= today, ban_infractor **DF** null) |
| R08 | requests(<ins>user1_id</ins>-\>user, <ins>user2_id</ins>-\>user **CK** user1_id <> user2_id) |
| R09 | follows(<ins>user1_id</ins>-\>user, <ins>user2_id</ins>-\>user **CK** user1_id <> user2_id) |
| R10 | blocks(<ins>user1_id</ins>-\>user, <ins>user2_id</ins>-\>user **CK** user1_id <> user2_id) |
| R11 | like_post(<ins>user_id</ins>-\>user, <ins>post_id</ins>-\>post) |
| R12 | post(<ins>id</ins>, date **NN** **CK** date \<= today, text, media, author_id-\>user **NN**, group_id-\>group **NN**, edited **NN** **DF** false) |
| R13 | tag(<ins>id</ins>, hashtag **NN** **UK**) |
| R14 | post_tag(<ins>post_id</ins>-\>post, <ins>tag_id</ins>-\>tag) |
| R15 | message(<ins>id</ins>, time **CK** time \<= today, content **NN**, sender_id-\>user **NN**, receiver_id-\>user **NN**) |
| R16 | comment(<ins>id</ins>, text **NN**, date **NN** **CK** date \<= today, post_id-\>post **NN**, author_id-\>user **NN**) |
| R17 | like_comment(<ins>user_id</ins>-\>user, <ins>comment_id</ins>-\>comment) |
| R18 | groups(<ins>id</ins>, country_id-\>country **NN**, description **NN**, banner_pic, approved **DF** null, subgroup_id-\>groups) |
| R19 | country(<ins>id</ins>, name **NN**, city_id-\>country) |
| R20 | owner(<ins>user_id</ins>-\>user, <ins>group_id</ins>-\>group) |
| R21 | members(<ins>user_id</ins>-\>user, <ins>group_id</ins>-\>group) |
| R22 | group_invitation(<ins>user_id</ins>-\>user, <ins>group_id</ins>-\>group) |
| R23 | report_notification(<ins>id</ins>, time **NN** **CK** time \<= today, notified_id-\>admin **NN**, report_id-\>report **NN**, opened **NN** **DF** false) |
| R24 | common_help_notification(<ins>id</ins>, time **NN** **CK** time \<= today, notified_id-\>admin **NN**, common_help_id-\>common_help **NN**, opened **NN** **DF** false) |
| R25 | appeal_notification(<ins>id</ins>, time **NN** **CK** time \<= today, notified_id-\>admin **NN**, unban_request_id-\>unban_request **NN**, opened **NN** **DF** false) |
| R26 | group_creation_notification(<ins>id</ins>, time **NN** **CK** time \<= today, notified_id-\>admin **NN**, group_id-\>group **NN**, opened **NN** **DF** false,) |
| R27 | follow_notification(<ins>id</ins>, time **NN** **CK** time \<= today, notified_id-\>user **NN**, notification_type **CK** notification_type **IN** follow_notification_types, opened **NN** **DF** false) |
| R28 | new_message_notification(<ins>id</ins>, time **NN** **CK** time \<= today, notified_id-\>user **NN**, message_id-\>message **NN**, opened **NN** **DF** false) |
| R29 | comment_notification(<ins>id</ins>, time **NN** **CK** time \<= today, notified_id-\>user **NN**, comment_id-\>comment **NN**, notification_type **CK** notification_type **IN** comment_notification_types, opened **NN** **DF** false) |
| R30 | post_notification(<ins>id</ins>, time **NN** **CK** time \<= today, notified_id-\>user **NN**, post_id-\>post **NN**, notification_type **CK** notification_type **IN** post_notification_types, opened **NN** **DF** false) |
| R31 | group_notification(<ins>id</ins>, time **NN** **CK** time \<= today, notified_id-\>user **NN**, group_id-\>group **NN**, notification_type **CK** notification_type **IN** group_notification_types, opened **NN** **DF** false) |
| R32 | banned_member(<ins>user_id</ins>-\>user, <ins>group_id</ins>-\>group) |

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
| FD0301 | {id} → {ban_date} |
| **NORMAL FORM** | BCNF |

| **TABLE R04** | unban_request |
|---------------|---------------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD0401 | {id} → {title, description, banned_user_id, date, accept_appeal} |
| **NORMAL FORM** | BCNF |

| **TABLE R05** | common_Help |
|---------------|-------------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD0501 | {id} → {title, description, user_id, date} |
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
| FD0701 | {id} → {description, evaluater_id, reporter_id, infractor_id, date, ban_infractor} |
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
| FD1801 | {id} → {country, description, banner_pic} |
| **NORMAL FORM** | BCNF |

| **TABLE R19** | country |
|---------------|----------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD1901 | {id} -> {name, city} |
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

| **TABLE R23** | report_notification |
|---------------|---------------------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD2301 | {id} → {time, notified_id, report_id, opened} |
| **NORMAL FORM** | BCNF |

| **TABLE R24** | common_help_notification |
|---------------|--------------------------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD2401 | {id} → {time, notified_id, common_help_id, opened} |
| **NORMAL FORM** | BCNF |

| **TABLE R25** | appeal_notification |
|---------------|---------------------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD2501 | {id} → {time, notified_id, unban_request_id, opened} |
| **NORMAL FORM** | BCNF |

| **TABLE R26** | group_creation_notification |
|---------------|-----------------------------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD2601 | {id} → {time, notified_id, group_id, opened} |
| **NORMAL FORM** | BCNF |

| **TABLE R27** | follow_notification |
|---------------|---------------------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD2701 | {id} → {time, notified_id, notification_type, opened} |
| **NORMAL FORM** | BCNF |

| **TABLE R28** | new_message_notification |
|---------------|--------------------------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD2801 | {id} → {time, notified_id, message_id, opened} |
| **NORMAL FORM** | BCNF |

| **TABLE R29** | comment_notification |
|---------------|----------------------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD2901 | {id} → {time, notified_id, comment_id, notification_type, opened} |
| **NORMAL FORM** | BCNF |

| **TABLE R30** | post_notification |
|---------------|-------------------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD3001 | {id} → {time, notified_id, post_id, notification_type, opened} |
| **NORMAL FORM** | BCNF |

| **TABLE R31** | group_notification |
|---------------|--------------------|
| **Keys** | { id } |
| **Functional Dependencies:** |  |
| FD3101 | {id} → {time, notified_id, group_id, notification_type, opened} |
| **NORMAL FORM** | BCNF |

| **TABLE R32** | banned_member |
|---------------|---------|
| **Keys** | { user_id, group_id } |
| **Functional Dependencies:** |  |
| FD3201 | _none_ |
| **NORMAL FORM** | BCNF |

Since all relations are in the Boyce–Codd Normal Form (BCNF), the relational schema presented above is also in the BCNF and, therefore, the schema does not need to be further normalized.

---

## A6: Indexes, triggers, transactions and database population

In this artifact, we estimated the database workload present on _Travellers_, so we could be aware of which aspects should be optimized and define Indeces for our project. To keep data integrity within the project, we also defined Triggers and Transactions, and provided a justification for their use in the social network.

### 1\. Database Workload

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
<td>group_creation</td>
<td>10</td>
<td>10</td>
</tr>
<tr>
<td>RS24</td>
<td>report_notification</td>
<td>10</td>
<td>10</td>
</tr>
<tr>
<td>RS25</td>
<td>common_help_notification</td>
<td>10</td>
<td>10</td>
</tr>
<tr>
<td>RS26</td>
<td>apeal_notification</td>
<td>10</td>
<td>10</td>
</tr>
<tr>
<td>RS27</td>
<td>group_creation_notification</td>
<td>1k</td>
<td>10</td>
</tr>
<tr>
<td>RS28</td>
<td>follow_notification</td>
<td>100</td>
<td>10</td>
</tr>
<tr>
<td>RS29</td>
<td>new_message_notification</td>
<td>100k</td>
<td>1k</td>
</tr>
<tr>
<td>RS30</td>
<td>comment_notification</td>
<td>1k</td>
<td>100</td>
</tr>
<tr>
<td>RS31</td>
<td>post_notification</td>
<td>1k</td>
<td>100</td>
</tr>
<tr>
<td>RS32</td>
<td>group_notification</td>
<td>1k</td>
<td>100</td>
</tr>
</table>

Table X: Travellers workload

### 2\. Proposed Indices

#### 2.1. Performance Indices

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
| **SQL code** | `CREATE INDEX post_notified_id ON post_notification USING hash (notified_id);` |

#### 2.2. Full-text Search Indices

<table>
<tr>
<th>Index</th>
<th>IDX04</th>
</tr>
<tr>
<td>

**Index relation**
</td>
<td>users</td>
</tr>
<tr>
<td>

**Index attributes**
</td>
<td>name, username</td>
</tr>
<tr>
<td>

**Index type**
</td>
<td>GIN</td>
</tr>
<tr>
<td>

**Clustering**
</td>
<td>No</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>
To provide full-text search feature to look for users based on maching names or usernames.The type of this index is GIN because no frequent changes are expected in these fields.
</td>
</tr>
<tr>
<td colspan="2">

```sql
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
```
</td>
</tr>
</table>

<table>
<tr>
<th>Index</th>
<th>IDX05</th>
</tr>
<tr>
<td>

**Index relation**
</td>
<td>post</td>
</tr>
<tr>
<td>

**Index attributes**
</td>
<td>text</td>
</tr>
<tr>
<td>

**Index type**
</td>
<td>>GIN</td>
</tr>
<tr>
<td>

**Clustering**
<td>No</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>
To provide full-text search feature to look for posts based on maching texts.The type of this index is GIN because no changes are expected in these fields.
</td>
</tr>
<tr>
<td colspan="2">

```sql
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
```
</td>
</tr>
</table>

<table>
<tr>
<th>Index</th>
<th>IDX06</th>
</tr>
<tr>
<td>

**Index relation**
</td>
<td>groups</td>
</tr>
<tr>
<td>

**Index attributes**
</div>
</td>
<td>name</td>
</tr>
<tr>
<td>

**Index type**
</td>
<td>>GIN</td>
</tr>
<tr>
<td>

**Clustering**
</td>
<td>No</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>
To provide full-text search feature to look for groups based on maching name. The type of this index is GIN because no changes are expected in these fields.
</td>
</tr>
<tr>
<td colspan="2">

```sql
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
```
</td>
</tr>
</table>

<table>
<tr>
<th>Index</th>
<th>IDX07</th>
</tr>
<tr>
<td>

**Index relation**
</td>
<td>tag</td>
</tr>
<tr>
<td>

**Index attributes**
</td>
<td>hashtag</td>
</tr>
<tr>
<td>

**Index type**
</td>
<td>GIN</td>
</tr>
<tr>
<td>

**Clustering**
</td>
<td>No</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>
To provide full-text search feature to look for tags based on maching hashtags.The type of this index is GIN because no changes are expected in these fields.
</td>
</tr>
<tr>
<td colspan="2">

```sql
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
```

</div></td>
</tr>
</table>

### 3\. Triggers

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
<td colspan="2">

```sql
CREATE FUNCTION verify_post_likes() RETURNS TRIGGER AS

\$BODY\$

BEGIN

IF EXISTS (SELECT \* FROM like_post WHERE NEW.user_id = user_id AND NEW.post_id = post_id) THEN

RAISE EXCEPTION 'Users may only like a post once';

END IF;

RETURN NEW;

END

\$BODY\$

LANGUAGE plpgsql;

CREATE TRIGGER verify_post_likes

BEFORE INSERT OR UPDATE ON like_post

FOR EACH ROW

EXECUTE PROCEDURE verify_post_likes();
```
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
<td colspan="2">

```sql
CREATE FUNCTION verify_comment_likes() RETURNS TRIGGER AS

\$BODY\$

BEGIN

IF EXISTS (SELECT \* FROM like_comment WHERE NEW.user_id = user_id AND NEW.comment_id = comment_id) THEN

RAISE EXCEPTION 'Users may only like a comment once';

END IF;

RETURN NEW;

END

\$BODY\$

LANGUAGE plpgsql;

CREATE TRIGGER verify_comment_likes

BEFORE INSERT OR UPDATE ON like_comment

FOR EACH ROW

EXECUTE PROCEDURE verify_comment_likes();
```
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
<td colspan="2">

```sql
CREATE FUNCTION verify_group_post() RETURNS TRIGGER AS

\$BODY\$

BEGIN

IF NOT EXISTS (SELECT \* FROM members WHERE NEW.author_id = user_id AND NEW.group_id = group_id)

AND NEW.group_id IS NOT NULL THEN

RAISE EXCEPTION 'Users may only post to groups they are members of';

END IF;

RETURN NEW;

END

\$BODY\$

LANGUAGE plpgsql;

CREATE TRIGGER verify_group_post

BEFORE INSERT OR UPDATE ON post

FOR EACH ROW

EXECUTE PROCEDURE verify_group_post();
```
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
<td colspan="2">

```sql
CREATE FUNCTION verify_self_follow() RETURNS TRIGGER AS

\$BODY\$

BEGIN

IF NEW.user1_id = NEW.user2_id THEN

RAISE EXCEPTION 'Users cannot follow themselves';

END IF;

RETURN NEW;

END

\$BODY\$

LANGUAGE plpgsql;

CREATE TRIGGER verify_self_follow

BEFORE INSERT OR UPDATE ON follows

FOR EACH ROW

EXECUTE PROCEDURE verify_self_follow();
```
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
<td colspan="2">

```sql
CREATE FUNCTION group_owner() RETURNS TRIGGER AS

\$BODY\$

BEGIN

INSERT INTO members (user_id, group_id) VALUES (NEW.user_id, NEW.group_id);

RETURN NEW;

END

\$BODY\$

LANGUAGE plpgsql;

CREATE TRIGGER group_owner

AFTER INSERT ON owner

FOR EACH ROW

EXECUTE PROCEDURE group_owner;
```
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
<td colspan="2">

```sql
CREATE FUNCTION verify_follow_request() RETURNS TRIGGER AS

\$BODY\$

BEGIN

IF EXISTS

(SELECT \* FROM follows WHERE NEW.user1_id = user1_id AND NEW.user2_id = user2_id) THEN

RAISE EXCEPTION 'Users cannot request to follow someone they are already following';

END IF;

RETURN NEW;

END

\$BODY\$

LANGUAGE plpgsql;

CREATE TRIGGER verify_follow_request

BEFORE INSERT ON requests

FOR EACH ROW

EXECUTE PROCEDURE verify_follow_request();
```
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
<td colspan="2">

```sql
CREATE FUNCTION verify_self_follow_request() RETURNS TRIGGER AS

\$BODY\$

BEGIN

IF NEW.user1_id = NEW.user2_id THEN

RAISE EXCEPTION 'Users cannot request to follow themselves';

END IF;

RETURN NEW;

END

\$BODY\$

LANGUAGE plpgsql;

CREATE TRIGGER verify_self_follow_request

BEFORE INSERT OR UPDATE ON requests

FOR EACH ROW

EXECUTE PROCEDURE verify_self_follow_request();
```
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
<td colspan="2">

```sql
CREATE FUNCTION verify_priv_follow_request() RETURNS TRIGGER AS

\$BODY\$

BEGIN

IF EXISTS

(SELECT \* FROM users WHERE NEW.user2_id = id AND profile_private = false) THEN

RAISE EXCEPTION 'Follow requests can only be sent to private profiles';

END IF;

RETURN NEW;

END

\$BODY\$

LANGUAGE plpgsql;

CREATE TRIGGER verify_priv_follow_request

BEFORE INSERT OR UPDATE ON requests

FOR EACH ROW

EXECUTE PROCEDURE verify_priv_follow_request();
```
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
<td colspan="2">

```sql
CREATE FUNCTION verify_group_invite() RETURNS TRIGGER AS

\$BODY\$

BEGIN

IF EXISTS

(SELECT \* FROM members WHERE NEW.user_id = user_id AND NEW.group_id = group_id) THEN

RAISE EXCEPTION 'Users cannot be invited to join a group they are already a part of';

END IF;

RETURN NEW;

END

\$BODY\$

LANGUAGE plpgsql;

CREATE TRIGGER verify_group_invite

BEFORE INSERT ON group_invitation

FOR EACH ROW

EXECUTE PROCEDURE verify_group_invite();
```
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
<td colspan="2">

```sql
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
```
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
<td colspan="2">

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
<td colspan="2">

```sql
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
```
</td>
</tr>
</table>

### 4\. Transactions

<table>
<tr>
<th>

**Transaction**
</th>
<th>TRAN01</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>
When a comment in a user's post is made, the user is notified of it.
</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>
In order to maintain consistency, it's necessary to use a transaction to ensure that all the code executes without errors. If an error occurs, a ROLLBACK is issued (e.g. when the notifaction fails to be delivered). The isolation level is Repeatable Read, because, otherwise, an update of comment_id_seq could happen, due to an insert in the table work committed by a concurrent transaction, and as a result, inconsistent data would be stored.
</td>
</tr>
<tr>
<td>

**Isolation Level**
</td>
<td>
REPEATABLE READ
</td>
</tr>
<tr>
<td colspan="2">

```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ

INSERT INTO comments (text, date, post_id, author_id)
    VALUES ($text, $date, $post_id, $author_id);

INSERT INTO comment_notification (time, sender_id, notified_id, comment_id, notification_type)
    VALUES (current_timestamp, $author_id, $notified_id, currval('comment_id_seq'), 'new_comment');

END TRANSACTION;
```
</td>
</tr>
</table>

<table>
<tr>
<th>

**Transaction**
</th>
<th>TRAN02</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>
When a user replies to someone's comment, the user that made the original comment is notified of it.
</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>
In order to maintain consistency, it's necessary to use a transaction to ensure that all the code executes without errors. If an error occurs, a ROLLBACK is issued (e.g. when the notifaction fails to be delivered). The isolation level is Repeatable Read, because, otherwise, an update of comment_id_seq could happen, due to an insert in the table work committed by a concurrent transaction, and as a result, inconsistent data would be stored.
</td>
</tr>
<tr>
<td>

**Isolation Level**
</td>
<td>
REPEATABLE READ
</td>
</tr>
<tr>
<td colspan="2">

```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ

INSERT INTO comments (text, date, post_id, author_id)
    VALUES ($text, $date, $post_id, $author_id);

INSERT INTO comment_notification (time, sender_id, notified_id, comment_id, notification_type)
    VALUES (current_timestamp, $sender_id, $notified_id, currval('comment_id_seq'), 'reply_comment');

END TRANSACTION;
```
</td>
</tr>
</table>

<table>
<tr>
<th>

**Transaction**
</th>
<th>TRAN03</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>
When a some user likes other user's post, the user that published the post is notified of it.
</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>
In order to maintain consistency, it's necessary to use a transaction to ensure that all the code executes without errors. If an error occurs, a ROLLBACK is issued (e.g. when the notifaction fails to be delivered). The isolation level is Repeatable Read, because, otherwise, an update of post_id_seq could happen, due to an insert in the table work committed by a concurrent transaction, and as a result, inconsistent data would be stored.
</td>
</tr>
<tr>
<td>

**Isolation Level**
</td>
<td>
REPEATABLE READ
</td>
</tr>
<tr>
<td colspan="2">

```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ

INSERT INTO like_post (user_id, post_id) VALUES ($senderID, $post_id);

INSERT INTO post_notification (time, sender_id, notified_id, post_id, notification_type)
    VALUES (current_timestamp, $senderID, $notifiedID, $postID, 'new_like');

END TRANSACTION;
```
</td>
</tr>
</table>

<table>
<tr>
<th>

**Transaction**
</th>
<th>TRAN04</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>
When a user likes someone's comment, the user that made the original comment is notified of it.
</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>
In order to maintain consistency, it's necessary to use a transaction to ensure that all the code executes without errors. If an error occurs, a ROLLBACK is issued (e.g. when the notifaction fails to be delivered). The isolation level is Repeatable Read, because, otherwise, an update could happen, due to an insert in the table work committed by a concurrent transaction, and as a result, inconsistent data would be stored.
</td>
</tr>
<tr>
<td>

**Isolation Level**
</td>
<td>
REPEATABLE READ
</td>
</tr>
<tr>
<td colspan="2">

```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ

INSERT INTO like_comment (user_id, comment_id) VALUES ($senderID, $comment_id);

INSERT INTO comment_notification (time, sender_id, notified_id, comment_id, notification_type)
    VALUES (current_timestamp, $senderID, $notifiedID, $commentID, 'liked_comment');
COMMIT;

END TRANSACTION;
```
</td>
</tr>
</table>

<table>
<tr>
<th>

**Transaction**
</th>
<th>TRAN05</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>
When a user asks to follow another user, the user that is asked to be followed is notified of it.
</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>
In order to maintain consistency, it's necessary to use a transaction to ensure that all the code executes without errors. If an error occurs, a ROLLBACK is issued (e.g. when the notifaction fails to be delivered). The isolation level is Repeatable Read, because, otherwise, an update could happen, due to an insert in the table work committed by a concurrent transaction, and as a result, inconsistent data would be stored.
</td>
</tr>
<tr>
<td>

**Isolation Level**
</td>
<td>
REPEATABLE READ
</td>
</tr>
<tr>
<td colspan="2">

```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ

INSERT INTO requests (user1_id, user2_id) VALUES ($senderID, $notifiedID)

INSERT INTO follow_notification (time, sender_id, notified_id, notification_type)
    VALUES (current_timestamp, $senderID, $notifiedID, 'follow_request');

END TRANSACTION;
```
</td>
</tr>
</table>

<table>
<tr>
<th>

**Transaction**
</th>
<th>TRAN06</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>
When a user is invited to be part of a group, the invited user is notified of it.
</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>
In order to maintain consistency, it's necessary to use a transaction to ensure that all the code executes without errors. If an error occurs, a ROLLBACK is issued (e.g. when the notifaction fails to be delivered). The isolation level is Repeatable Read, because, otherwise, an update could happen, due to an insert in the table work committed by a concurrent transaction, and as a result, inconsistent data would be stored.
</td>
</tr>
<tr>
<td>

**Isolation Level**
</td>
<td>
REPEATABLE READ
</td>
</tr>
<tr>
<td colspan="2">

```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ

INSERT INTO group_invitation (user_id, group_id) VALUES ($notifiedID, $groupID);

INSERT INTO group_notification (time, sender_id, notified_id, group_id, notification_type)
    VALUES (current_timestamp, $senderID, $notifiedID, $groupID, 'group_invite');


END TRANSACTION;
```
</td>
</tr>
</table>

<table>
<tr>
<th>

**Transaction**
</th>
<th>TRAN07</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>
When a user reports another user, an admin is notified of it.
</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>
In order to maintain consistency, it's necessary to use a transaction to ensure that all the code executes without errors. If an error occurs, a ROLLBACK is issued (e.g. when the notifaction fails to be delivered). The isolation level is Repeatable Read, because, otherwise, an update could happen, due to an insert in the table work committed by a concurrent transaction, and as a result, inconsistent data would be stored.
</td>
</tr>
<tr>
<td>

**Isolation Level**
</td>
<td>
REPEATABLE READ
</td>
</tr>
<tr>
<td colspan="2">

```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ

INSERT INTO report (description, evaluater_id, reporter_id, infractor_id)
    VALUES ($reportID->description, $adminID, $reportID, $userID);

INSERT INTO report_notification (time, admin_id, user_id, report_id)
    VALUES (current_timestamp, $adminID, $reportID, $reportID);


END TRANSACTION;
```
</td>
</tr>
</table>

<table>
<tr>
<th>

**Transaction**
</th>
<th>TRAN08</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>
When a user fills the form to ask for help related to the website, and admin is notified of it.
</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>
In order to maintain consistency, it's necessary to use a transaction to ensure that all the code executes without errors. If an error occurs, a ROLLBACK is issued (e.g. when the notifaction fails to be delivered). The isolation level is Repeatable Read, because, otherwise, an update could happen, due to an insert in the table work committed by a concurrent transaction, and as a result, inconsistent data would be stored.
</td>
</tr>
<tr>
<td>

**Isolation Level**
</td>
<td>
REPEATABLE READ
</td>
</tr>
<tr>
<td colspan="2">

```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ

INSERT INTO common_help (title, description, user_id)
    VALUES ($commonHelpID->title, $commonHelpID->description, $userID);

INSERT INTO common_help_notification (time, admin_id, user_id, common_help_id)
    VALUES (current_timestamp, $adminID, $userID, $commonHelpID);


END TRANSACTION;
```
</td>
</tr>
</table>

<table>
<tr>
<th>

**Transaction**
</th>
<th>TRAN09</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>
When a banned user tries to appeal for the removal of his ban situation, an admin is notified of it.
</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>
In order to maintain consistency, it's necessary to use a transaction to ensure that all the code executes without errors. If an error occurs, a ROLLBACK is issued (e.g. when the notifaction fails to be delivered). The isolation level is Repeatable Read, because, otherwise, an update could happen, due to an insert in the table work committed by a concurrent transaction, and as a result, inconsistent data would be stored.
</td>
</tr>
<tr>
<td>

**Isolation Level**
</td>
<td>
REPEATABLE READ
</td>
</tr>
<tr>
<td colspan="2">

```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ

INSERT INTO unban_request (title, description, banned_user_id)
    VALUES ($unbanRequestID->title, $unbanRequestID->description, $userID);

INSERT INTO appeal_notification (time, admin_id, user_id, unban_request_id)
    VALUES (current_timestamp, $adminID, $userID, $unbanRequestID);


END TRANSACTION;
```
</td>
</tr>
</table>

<table>
<tr>
<th>

**Transaction**
</th>
<th>TRAN10</th>
</tr>
<tr>
<td>

**Description**
</td>
<td>
When a user wants to propose the creation of a group, and admin is notified of it.
</td>
</tr>
<tr>
<td>

**Justification**
</td>
<td>
In order to maintain consistency, it's necessary to use a transaction to ensure that all the code executes without errors. If an error occurs, a ROLLBACK is issued (e.g. when the notifaction fails to be delivered). The isolation level is Repeatable Read, because, otherwise, an update could happen, due to an insert in the table work committed by a concurrent transaction, and as a result, inconsistent data would be stored.
</td>
</tr>
<tr>
<td>

**Isolation Level**
</td>
<td>
REPEATABLE READ
</td>
</tr>
<tr>
<td colspan="2">

```sql
BEGIN TRANSACTION;

SET TRANSACTION ISOLATION LEVEL REPEATABLE READ

INSERT INTO groups (name, description, banner_pic)
    VALUES ($name, $description, $banner_pic);

INSERT INTO group_creation_notification (time, admin_id, user_id, group_id
    VALUES (current_timestamp, $adminID, $userID, $groupID);


END TRANSACTION;
```
</td>
</tr>
</table>

## Annex A. SQL Code

*Travellers* Database Schema is available in Annexes and in the file schema.sql in the main repository.

*Travellers* Database Populate is available in Annexes and in the file populate.sql in the main repository.

### A.1. Database schema

```sql

create schema if not exists lbaw2346;

SET DateStyle TO European;

-- Drop existing tables and types if they exist

DROP TABLE IF EXISTS report_notification CASCADE;
DROP TABLE IF EXISTS common_help_notification CASCADE;
DROP TABLE IF EXISTS appeal_notification CASCADE;
DROP TABLE IF EXISTS group_creation_notification CASCADE;
DROP TABLE IF EXISTS follow_notification CASCADE;
DROP TABLE IF EXISTS new_message_notification CASCADE;
DROP TABLE IF EXISTS comment_notification CASCADE;
DROP TABLE IF EXISTS post_notification CASCADE;
DROP TABLE IF EXISTS group_notification CASCADE;
DROP TABLE IF EXISTS group_invitation CASCADE;
DROP TABLE IF EXISTS group_creation CASCADE;
DROP TABLE IF EXISTS members CASCADE;
DROP TABLE IF EXISTS owner CASCADE;
DROP TABLE IF EXISTS subgroup CASCADE;
DROP TABLE IF EXISTS groups CASCADE;
DROP TABLE IF EXISTS like_comment CASCADE;
DROP TABLE IF EXISTS comments CASCADE;
DROP TABLE IF EXISTS message CASCADE;
DROP TABLE IF EXISTS post_tag CASCADE;
DROP TABLE IF EXISTS tag CASCADE;
DROP TABLE IF EXISTS post CASCADE;
DROP TABLE IF EXISTS like_post CASCADE;
DROP TABLE IF EXISTS blocks CASCADE;
DROP TABLE IF EXISTS follows CASCADE;
DROP TABLE IF EXISTS requests CASCADE;
DROP TABLE IF EXISTS report CASCADE;
DROP TABLE IF EXISTS faq CASCADE;
DROP TABLE IF EXISTS common_help CASCADE;
DROP TABLE IF EXISTS unban_request CASCADE;
DROP TABLE IF EXISTS banned CASCADE;
DROP TABLE IF EXISTS admin CASCADE;
DROP TABLE IF EXISTS users CASCADE;

DROP TYPE IF EXISTS comment_notification_types;
DROP TYPE IF EXISTS post_notification_types;
DROP TYPE IF EXISTS group_notification_types;
DROP TYPE IF EXISTS follow_notification_types;

DROP FUNCTION IF EXISTS users_search_update CASCADE;
DROP FUNCTION IF EXISTS post_search_update CASCADE;
DROP FUNCTION IF EXISTS groups_search_update CASCADE;
DROP FUNCTION IF EXISTS tag_search_update CASCADE;
DROP FUNCTION IF EXISTS verify_post_likes CASCADE;
DROP FUNCTION IF EXISTS verify_comment_likes CASCADE;
DROP FUNCTION IF EXISTS verify_group_post CASCADE;
DROP FUNCTION IF EXISTS verify_self_follow CASCADE;
DROP FUNCTION IF EXISTS group_owner CASCADE;
DROP FUNCTION IF EXISTS verify_follow_request CASCADE;
DROP FUNCTION IF EXISTS verify_self_follow_request CASCADE;
DROP FUNCTION IF EXISTS verify_priv_follow_request CASCADE;
DROP FUNCTION IF EXISTS verify_group_invite CASCADE;
DROP FUNCTION IF EXISTS delete_group CASCADE;
DROP FUNCTION IF EXISTS delete_post CASCADE;
DROP FUNCTION IF EXISTS delete_comment CASCADE;

-- Types

CREATE TYPE comment_notification_types AS ENUM('mention_comment', 'liked_comment', 'new_comment', 'reply_comment');
CREATE TYPE post_notification_types AS ENUM('new_like', 'mention_description');
CREATE TYPE group_notification_types AS ENUM('group_invite', 'group_join', 'group_leave', 'group_ban', 'group_owner');
CREATE TYPE follow_notification_types AS ENUM('follow_request', 'follow_accept');

-- Create tables

CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    username VARCHAR(255) UNIQUE,
    name VARCHAR(255),
    country VARCHAR(255),
    email VARCHAR(255) UNIQUE,
    password VARCHAR(255),
    profile_photo TEXT,
    profile_private BOOLEAN DEFAULT false,
    is_deleted BOOLEAN DEFAULT false
);

CREATE TABLE admin (
    user_id INT PRIMARY KEY REFERENCES users(id)
);

CREATE TABLE banned (
    user_id INT PRIMARY KEY REFERENCES users(id)
);

CREATE TABLE unban_request (
    id SERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    description TEXT NOT NULL,
    banned_user_id INT REFERENCES banned(user_id) NOT NULL
);

CREATE TABLE common_help (
    id SERIAL PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    description TEXT NOT NULL,
    user_id INT REFERENCES users(id) NOT NULL
);

CREATE TABLE faq (
    id SERIAL PRIMARY KEY,
    answer TEXT NOT NULL,
    question VARCHAR(255) UNIQUE NOT NULL,
    last_edited DATE NOT NULL CHECK (last_edited <= now()),
    author_id INT REFERENCES admin(user_id)
);

CREATE TABLE report (
    id SERIAL PRIMARY KEY,
    description TEXT NOT NULL,
    evaluater_id INT REFERENCES admin(user_id) NOT NULL,
    reporter_id INT REFERENCES users(id) NOT NULL,
    infractor_id INT REFERENCES users(id) NOT NULL
);

CREATE TABLE requests (
    user1_id INT REFERENCES users(id) NOT NULL,
    user2_id INT REFERENCES users(id) NOT NULL,
    PRIMARY KEY (user1_id, user2_id)
);

CREATE TABLE follows (
    user1_id INT REFERENCES users(id) NOT NULL,
    user2_id INT REFERENCES users(id) NOT NULL,
    PRIMARY KEY (user1_id, user2_id)
);

CREATE TABLE blocks (
    user1_id INT REFERENCES users(id) NOT NULL,
    user2_id INT REFERENCES users(id) NOT NULL,
    PRIMARY KEY (user1_id, user2_id)
);

CREATE TABLE groups (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    description TEXT NOT NULL,
    banner_pic TEXT
);

CREATE TABLE subgroup (
    subgroup_id INT REFERENCES groups(id) PRIMARY KEY,
    group_id INT REFERENCES groups(id) NOT NULL
);

CREATE TABLE post (
    id SERIAL PRIMARY KEY,
    date DATE NOT NULL CHECK (date <= now()),
    text TEXT,
    media TEXT,
    author_id INT REFERENCES users(id) NOT NULL,
    group_id INT REFERENCES groups(id) NOT NULL,
    edited BOOLEAN DEFAULT false
);

CREATE TABLE like_post (
    user_id INT REFERENCES users(id) NOT NULL,
    post_id INT REFERENCES post(id) NOT NULL,
    PRIMARY KEY (user_id, post_id)
);

CREATE TABLE tag (
    id SERIAL PRIMARY KEY,
    hashtag VARCHAR(255) NOT NULL
);

CREATE TABLE post_tag (
    post_id INT REFERENCES post(id) NOT NULL,
    tag_id INT REFERENCES tag(id) NOT NULL,
    PRIMARY KEY (post_id, tag_id)
);

CREATE TABLE message (
    id SERIAL PRIMARY KEY,
    time DATE NOT NULL CHECK (time <= now()),
    content TEXT NOT NULL,
    sender_id INT REFERENCES users(id) NOT NULL,
    receiver_id INT REFERENCES users(id) NOT NULL
);

CREATE TABLE comments (
    id SERIAL PRIMARY KEY,
    text TEXT NOT NULL,
    date DATE NOT NULL CHECK (date <= now()),
    post_id INT REFERENCES post(id) NOT NULL,
    author_id INT REFERENCES users(id) NOT NULL
);

CREATE TABLE like_comment (
    user_id INT REFERENCES users(id) NOT NULL,
    comment_id INT REFERENCES comments(id) NOT NULL,
    PRIMARY KEY (user_id, comment_id)
);

CREATE TABLE owner (
    user_id INT REFERENCES users(id) NOT NULL,
    group_id INT REFERENCES groups(id) NOT NULL,
    PRIMARY KEY (user_id, group_id)
);

CREATE TABLE members (
    user_id INT REFERENCES users(id) NOT NULL,
    group_id INT REFERENCES groups(id) NOT NULL,
    PRIMARY KEY (user_id, group_id)
);

CREATE TABLE group_invitation (
    user_id INT REFERENCES users(id) NOT NULL,
    group_id INT REFERENCES groups(id) NOT NULL,
    PRIMARY KEY (user_id, group_id)
);

CREATE TABLE group_creation (
    user_id INT REFERENCES users(id) NOT NULL,
    group_id INT REFERENCES groups(id) NOT NULL,
    PRIMARY KEY (user_id, group_id)
);

CREATE TABLE report_notification (
    id SERIAL PRIMARY KEY,
    time DATE NOT NULL CHECK (time <= now()),
    admin_id INT REFERENCES admin(user_id) NOT NULL,
    user_id INT REFERENCES users(id) NOT NULL,
    report_id INT REFERENCES report(id) NOT NULL,
    opened BOOLEAN DEFAULT false
);

CREATE TABLE common_help_notification (
    id SERIAL PRIMARY KEY,
    time DATE NOT NULL CHECK (time <= now()),
    admin_id INT REFERENCES admin(user_id) NOT NULL,
    user_id INT REFERENCES users(id) NOT NULL,
    common_help_id INT REFERENCES common_help(id) NOT NULL,
    opened BOOLEAN DEFAULT false
);

CREATE TABLE appeal_notification (
    id SERIAL PRIMARY KEY,
    time DATE NOT NULL CHECK (time <= now()),
    admin_id INT REFERENCES admin(user_id) NOT NULL,
    user_id INT REFERENCES users(id) NOT NULL,
    unban_request_id INT REFERENCES unban_request(id) NOT NULL,
    opened BOOLEAN DEFAULT false
);

CREATE TABLE group_creation_notification (
    id SERIAL PRIMARY KEY,
    time DATE NOT NULL CHECK (time <= now()),
    admin_id INT REFERENCES admin(user_id) NOT NULL,
    user_id INT REFERENCES users(id) NOT NULL,
    group_id INT REFERENCES groups(id) NOT NULL,
    opened BOOLEAN DEFAULT false
);

CREATE TABLE follow_notification (
    id SERIAL PRIMARY KEY,
    time DATE NOT NULL CHECK (time <= now()),
    sender_id INT REFERENCES users(id) NOT NULL,
    notified_id INT REFERENCES users(id) NOT NULL,
    notification_type follow_notification_types NOT NULL,
    opened BOOLEAN DEFAULT false
);

CREATE TABLE new_message_notification (
    id SERIAL PRIMARY KEY,
    time DATE NOT NULL CHECK (time <= now()),
    sender_id INT REFERENCES users(id) NOT NULL,
    notified_id INT REFERENCES users(id) NOT NULL,
    message_id INT REFERENCES message(id) NOT NULL,
    opened BOOLEAN DEFAULT false
);

CREATE TABLE comment_notification (
    id SERIAL PRIMARY KEY,
    time DATE NOT NULL CHECK (time <= now()),
    sender_id INT REFERENCES users(id) NOT NULL,
    notified_id INT REFERENCES users(id) NOT NULL,
    comment_id INT REFERENCES comments(id) NOT NULL,
    notification_type comment_notification_types NOT NULL,
    opened BOOLEAN DEFAULT false
);

CREATE TABLE post_notification (
    id SERIAL PRIMARY KEY,
    time DATE NOT NULL CHECK (time <= now()),
    sender_id INT REFERENCES users(id) NOT NULL,
    notified_id INT REFERENCES users(id) NOT NULL,
    post_id INT REFERENCES post(id) NOT NULL,
    notification_type post_notification_types NOT NULL,
    opened BOOLEAN DEFAULT false
);

CREATE TABLE group_notification (
    id SERIAL PRIMARY KEY,
    time DATE NOT NULL CHECK (time <= now()),
    sender_id INT REFERENCES users(id) NOT NULL,
    notified_id INT REFERENCES users(id) NOT NULL,
    group_id INT REFERENCES groups(id) NOT NULL,
    notification_type group_notification_types NOT NULL,
    opened BOOLEAN DEFAULT false
);

-- Performance Indexes

CREATE INDEX post_author_id ON post USING hash (author_id);

CREATE INDEX post_group_id ON post USING hash (group_id);

CREATE INDEX post_notified_id ON post_notification USING hash (notified_id);

-- FTS Indexes

-- Add column to users to store computed ts_vectors.
ALTER TABLE users
ADD COLUMN tsvectors TSVECTOR;
-- Create a function to automatically update ts_vectors.
CREATE FUNCTION users_search_update() RETURNS TRIGGER AS $$
BEGIN
IF TG_OP = 'INSERT' THEN
NEW.tsvectors = (
setweight(to_tsvector('portuguese', NEW.username), 'A') ||
setweight(to_tsvector('portuguese', NEW.name), 'B')
);
END IF;
IF TG_OP = 'UPDATE' THEN
IF (NEW.username <> OLD.username OR NEW.name <> OLD.name) THEN
NEW.tsvectors = (
setweight(to_tsvector('portuguese', NEW.username), 'A') ||
setweight(to_tsvector('portuguese', NEW.name), 'B')
);
END IF;
END IF;
RETURN NEW;
END $$
LANGUAGE plpgsql;
-- Create a trigger before insert or update on users
CREATE TRIGGER users_search_update
BEFORE INSERT OR UPDATE ON users
FOR EACH ROW
EXECUTE PROCEDURE users_search_update();
-- Create a GIN index for ts_vectors.
CREATE INDEX search_users ON users USING GIN (tsvectors);

-- Add column to post to store computed ts_vectors.
ALTER TABLE post
ADD COLUMN tsvectors TSVECTOR;
-- Create a function to automatically update ts_vectors.
CREATE FUNCTION post_search_update() RETURNS TRIGGER AS $$
BEGIN
IF TG_OP = 'INSERT' THEN
NEW.tsvectors = to_tsvector('portuguese', NEW.text);
END IF;
IF TG_OP = 'UPDATE' THEN
IF (NEW.text <> OLD.text) THEN
NEW.tsvectors = to_tsvector('portuguese', NEW.text);
END IF;
END IF;
RETURN NEW;
END $$
LANGUAGE plpgsql;
-- Create a trigger before insert or update on post
CREATE TRIGGER post_search_update
BEFORE INSERT OR UPDATE ON post
FOR EACH ROW
EXECUTE PROCEDURE post_search_update();
-- Create a GIN index for ts_vectors.
CREATE INDEX search_post ON post USING GIN (tsvectors);

-- Add column to post to store computed ts_vectors.
ALTER TABLE groups
ADD COLUMN tsvectors TSVECTOR;
-- Create a function to automatically update ts_vectors.
CREATE FUNCTION groups_search_update() RETURNS TRIGGER AS $$
BEGIN
IF TG_OP = 'INSERT' THEN
NEW.tsvectors = to_tsvector('portuguese', NEW.name);
END IF;
IF TG_OP = 'UPDATE' THEN
IF (NEW.name <> OLD.name) THEN
NEW.tsvectors = to_tsvector('portuguese', NEW.name);
END IF;
END IF;
RETURN NEW;
END $$
LANGUAGE plpgsql;
-- Create a trigger before insert or update on groups
CREATE TRIGGER groups_search_update
BEFORE INSERT OR UPDATE ON groups
FOR EACH ROW
EXECUTE PROCEDURE groups_search_update();
-- Create a GIN index for ts_vectors.
CREATE INDEX search_groups ON groups USING GIN (tsvectors);

-- Add column to post to store computed ts_vectors.
ALTER TABLE tag
ADD COLUMN tsvectors TSVECTOR;
-- Create a function to automatically update ts_vectors.
CREATE FUNCTION tag_search_update() RETURNS TRIGGER AS $$
BEGIN
IF TG_OP = 'INSERT' THEN
NEW.tsvectors = to_tsvector('portuguese', NEW.hashtag);
END IF;
IF TG_OP = 'UPDATE' THEN
IF (NEW.hashtag <> OLD.hashtag) THEN
NEW.tsvectors = to_tsvector('portuguese', NEW.hashtag);
END IF;
END IF;
RETURN NEW;
END $$
LANGUAGE plpgsql;
-- Create a trigger before insert or update on tag
CREATE TRIGGER tag_search_update
BEFORE INSERT OR UPDATE ON tag
FOR EACH ROW
EXECUTE PROCEDURE tag_search_update();
-- Create a GIN index for ts_vectors.
CREATE INDEX search_tag ON tag USING GIN (tsvectors);

-- Triggers

-- TRIGGER01
-- Users may only like a post once (BR05)

CREATE FUNCTION verify_post_likes() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS (SELECT * FROM like_post WHERE NEW.user_id = user_id AND NEW.post_id = post_id) THEN
        RAISE EXCEPTION 'Users may only like a post once';
    END IF;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER verify_post_likes
    BEFORE INSERT OR UPDATE ON like_post
    FOR EACH ROW
    EXECUTE PROCEDURE verify_post_likes();

-- TRIGGER02
-- Users may only like a comment once (BR06)

CREATE FUNCTION verify_comment_likes() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS (SELECT * FROM like_comment WHERE NEW.user_id = user_id AND NEW.comment_id = comment_id) THEN
        RAISE EXCEPTION 'Users may only like a comment once';
    END IF;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER verify_comment_likes
    BEFORE INSERT OR UPDATE ON like_comment
    FOR EACH ROW
    EXECUTE PROCEDURE verify_comment_likes();

-- TRIGGER03
-- Users may only post to groups they are members of (BR07)

CREATE FUNCTION verify_group_post() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF NOT EXISTS (SELECT * FROM members WHERE NEW.author_id = user_id AND NEW.group_id = group_id) 
        AND NEW.group_id IS NOT NULL THEN
            RAISE EXCEPTION 'Users may only post to groups they are members of';
    END IF;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER verify_group_post
    BEFORE INSERT OR UPDATE ON post
    FOR EACH ROW
    EXECUTE PROCEDURE verify_group_post();

-- TRIGGER04
-- Users cannot follow themselves (BR08)

CREATE FUNCTION verify_self_follow() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF NEW.user1_id = NEW.user2_id THEN
        RAISE EXCEPTION 'Users cannot follow themselves';
    END IF;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER verify_self_follow
    BEFORE INSERT OR UPDATE ON follows
    FOR EACH ROW
    EXECUTE PROCEDURE verify_self_follow();

-- TRIGGER05
-- The owner of a group is automatically a member of that group (BR09)

CREATE FUNCTION group_owner() RETURNS TRIGGER AS
$BODY$
BEGIN
    INSERT INTO members (user_id, group_id) VALUES (NEW.user_id, NEW.group_id);
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER group_owner
    AFTER INSERT ON owner
    FOR EACH ROW
    EXECUTE PROCEDURE group_owner();

-- TRIGGER06
-- Users cannot request to follow someone they are already following (BR10)

CREATE FUNCTION verify_follow_request() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS 
        (SELECT * FROM follows WHERE NEW.user1_id = user1_id AND NEW.user2_id = user2_id) THEN
            RAISE EXCEPTION 'Users cannot request to follow someone they are already following';
    END IF;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER verify_follow_request
    BEFORE INSERT ON requests
    FOR EACH ROW
    EXECUTE PROCEDURE verify_follow_request();

-- TRIGGER07
-- Users cannot request to follow themselves (BR11)

CREATE FUNCTION verify_self_follow_request() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF NEW.user1_id = NEW.user2_id THEN
        RAISE EXCEPTION 'Users cannot request to follow themselves';
    END IF;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER verify_self_follow_request
    BEFORE INSERT OR UPDATE ON requests
    FOR EACH ROW
    EXECUTE PROCEDURE verify_self_follow_request();

-- TRIGGER08
-- Follow requests can only be sent to private profiles (BR12)

CREATE FUNCTION verify_priv_follow_request() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS 
        (SELECT * FROM users WHERE NEW.user2_id = id AND profile_private = false) THEN
            RAISE EXCEPTION 'Follow requests can only be sent to private profiles';
    END IF;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER verify_priv_follow_request
    BEFORE INSERT OR UPDATE ON requests
    FOR EACH ROW
    EXECUTE PROCEDURE verify_priv_follow_request();

-- TRIGGER09
-- Users cannot be invited to join a group they are already a part of (BR13)

CREATE FUNCTION verify_group_invite() RETURNS TRIGGER AS
$BODY$
BEGIN
    IF EXISTS 
        (SELECT * FROM members WHERE NEW.user_id = user_id AND NEW.group_id = group_id) THEN
            RAISE EXCEPTION 'Users cannot be invited to join a group they are already a part of';
    END IF;
    RETURN NEW;
END
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER verify_group_invite
    BEFORE INSERT ON group_invitation
    FOR EACH ROW
    EXECUTE PROCEDURE verify_group_invite();

-- TRIGGER10
-- When deleting a group it also deletes its subgroups, posts and notifications (BR15)

CREATE FUNCTION delete_group() RETURNS TRIGGER AS
$BODY$
BEGIN
    DELETE FROM subgroup WHERE OLD.id = subgroup.group_id;
    DELETE FROM post WHERE OLD.id = post.group_id;
    DELETE FROM group_invitation WHERE OLD.id = group_invitation.group_id;
    DELETE FROM group_notification WHERE OLD.id = group_notification.group_id;
    RETURN OLD;
END
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER delete_group
    BEFORE DELETE ON groups
    FOR EACH ROW
    EXECUTE PROCEDURE delete_group();

-- TRIGGER11
-- When deleting a post it also deletes its comments, likes and notifications (BR16)

CREATE FUNCTION delete_post() RETURNS TRIGGER AS
$BODY$
BEGIN
    DELETE FROM comments WHERE OLD.id = comments.post_id;
    DELETE FROM like_post WHERE OLD.id = like_post.post_id;
    DELETE FROM post_notification WHERE OLD.id = post_notification.post_id;
    RETURN OLD;
END
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER delete_post
    BEFORE DELETE ON post
    FOR EACH ROW
    EXECUTE PROCEDURE delete_post();

-- TRIGGER12
-- When deleting a comment it also deletes its likes and notifications (BR17)

CREATE FUNCTION delete_comment() RETURNS TRIGGER AS
$BODY$
BEGIN
    DELETE FROM like_comment WHERE OLD.id = like_comment.comment_id;
    DELETE FROM comment_notification WHERE OLD.id = comment_notification.comment_id;
    RETURN OLD;
END
$BODY$
LANGUAGE plpgsql;

CREATE TRIGGER delete_comment
    BEFORE DELETE ON comments
    FOR EACH ROW
    EXECUTE PROCEDURE delete_comment();

```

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
- Added ON DELETE CASCADE to foreign keys referencing Post to allow post deletion
3. 22/11/2023
- UML changed to account for the feedback given in class (created country class, and removed some unnecessary relations/attributes, given attribute date to report, and Help, boolean added to report appeal_ban, and removed comment_reply notification since it's out of the scope of Travellers)
- Changes to relation schema so they are equal to the changes in the UML
- Changes to the schema validation to account for the previous changes


---

GROUP2346, 21/10/2023

* Francisco Campos, up202108735@fe.up.pt (Editor)
* José Henrique Pinheiro, up202108879@fe.up.pt
* António Romão, up202108704@fe.up.pt
* Rui Teixeira, email