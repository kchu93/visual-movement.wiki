| Column Name | Data Type | Details
| --- | --- | --- |
| ID | t.integer | not null, primary key |
| Username | t.string | not null, unique: true |
| Email | t.string | not null, unique: true |
| Profile Picture (url)| t.string | not null |
| Password_Digest| t.string | not null |
| Session_token| t.string | not null |

