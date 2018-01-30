## Users
***

| Column Name | Data Type | Details
| --- | --- | --- |
| id | t.integer | not null, primary key |
| username | t.string | not null, unique: true, indexed |
| email | t.string | not null, unique: true, indexed|
| profile_picture (url)| t.string | not null |
| password_digest| t.string | not null |
| session_token| t.string | not null, unique: true, indexed |
| created_at| t.datetime | not null |
| updated_at| t.datetime | not null |

has_many images
has_many followers
has_many followed

## Images

***

| Column Name | Data Type | Details
| --- | --- | --- |
| id | t.integer | not null, primary key |
| image_url | t.string | not null |
| author_id | t.integer | not null, unique: true |
| description| t.string |  |
| created_at| t.datetime | not null |
| updated_at| t.datetime | not null |


author_id belongs to user
has_many likes

## Likes

***

| Column Name | Data Type | Details
| --- | --- | --- |
| id | t.integer | not null, primary key |
| image_id | t.string | not null |
| author_id | t.integer | not null|
| created_at| t.datetime | not null |
| updated_at| t.datetime | not null |

image_id points to image
author_id points to which author liked an image

## Follows

***

| Column Name | Data Type | Details
| --- | --- | --- |
| id | t.integer | not null, primary key |
| follower_id | t.integer | not null, unique: true |
| followed_id | t.integer | not null, unique: true|
| created_at| t.datetime | not null |
| updated_at| t.datetime | not null |


follower_id points to user
followed_id points to user


***

# **BONUS**

***


Location (to Image schema)
***

| Column Name | Data Type | Details
| --- | --- | --- |
| id | t.integer | not null, primary key |
| location_url | t.string | not null |
| created_at| t.datetime | not null |
| updated_at| t.datetime | not null |


Journal
***

| Column Name | Data Type | Details
| --- | --- | --- |
| id | t.integer | not null, primary key |
| title | t.string | not null |
| body | t.string | not null |
| image_id | t.integer | not null |
| created_at| t.datetime | not null |
| updated_at| t.datetime | not null |





