## Overview
![Database Overview](https://github.com/ntseng/aa-solo-react-project/blob/live/assets/images/Evernote%20Clone.png)

## Individual Tables
Here are the individual database tables and what their rows represent:
### Users
A User is a person signed up for the service.
| Users          | type      | constraints               |
|----------------|-----------|---------------------------|
| id             | int       | PRIMARY KEY               |
| username       | varchar   | UNIQUE, NOT NULL          |
| email          | varchar   | UNIQUE, NOT NULL, isEmail |
| hashedPassword | varchar   | NOT NULL                  |
| createdAt      | timestamp |                           |
| updatedAt      | timestamp |                           |

### Notebooks
Notebooks group notes together and have a searchable title.
| Notebooks | type      | constraints                 |
|-----------|-----------|-----------------------------|
| id        | int       | PRIMARY KEY                 |
| userId    | int       | NOT NULL, references: Users |
| title     | varchar   |                             |
| createdAt | timestamp |                             |
| updatedAt | timestamp |                             |

### Notes
Notes are the individual elements of information stored by their user. They can but do not need to belong to a notebook.
| Notes      | type      | constraints                 |
|------------|-----------|-----------------------------|
| id         | int       | PRIMARY KEY                 |
| userId     | int       | NOT NULL, references: Users |
| notebookId | int       | soft link to: Notebooks     |
| title      | varchar   |                             |
| content    | text      |                             |
| createdAt  | timestamp |                             |
| updatedAt  | timestamp |                             |