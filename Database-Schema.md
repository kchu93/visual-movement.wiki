## Users
***

| Column Name | Data Type | Details
| --- | --- | --- |
| ID | t.integer | not null, primary key |
| Username | t.string | not null, unique: true, indexed |
| Email | t.string | not null, unique: true, indexed|
| Profile Picture (url)| t.string | not null |
| Password_Digest| t.string | not null |
| Session_token| t.string | not null, unique: true, indexed |
| Created_at| t.datetime | not null |
| Updated_at| t.datetime | not null |

has_many images
has_many followers
has_many followed

## Images

***

| Column Name | Data Type | Details
| --- | --- | --- |
| ID | t.integer | not null, primary key |
| image_url | t.string | not null |
| author_id | t.integer | not null, unique: true |
| Profile Picture (url)| t.string | not null |
| Body| t.string |  |
| Created_at| t.datetime | not null |
| Updated_at| t.datetime | not null |

author_id belongs to user
has_many likes

## Likes

***

| Column Name | Data Type | Details
| --- | --- | --- |
| ID | t.integer | not null, primary key |
| image_id | t.string | not null |
| author_id | t.integer | not null|
| Created_at| t.datetime | not null |
| Updated_at| t.datetime | not null |

image_id points to image
author_id points to which author liked an image

## Follows

***

| Column Name | Data Type | Details
| --- | --- | --- |
| ID | t.integer | not null, primary key |
| Follower_id | t.integer | not null, unique: true |
| Followed_id | t.integer | not null, unique: true|
| Created_at| t.datetime | not null |
| Updated_at| t.datetime | not null |

Follower_id points to user
Followed_id points to user


***

# **BONUS**

***


Location (to Image schema)
***

| Column Name | Data Type | Details
| --- | --- | --- |
| ID | t.integer | not null, primary key |
| location_url | t.string | not null |
| Created_at| t.datetime | not null |
| Updated_at| t.datetime | not null |

Journal
***

| Column Name | Data Type | Details
| --- | --- | --- |
| ID | t.integer | not null, primary key |
| Title | t.string | not null |
| Body | t.string | not null |
| image_id | t.integer | not null |
| Created_at| t.datetime | not null |
| Updated_at| t.datetime | not null |




