# Database Schema
![Schema Image](https://i.imgur.com/I4WJXc1.png)

```
Table users {
  id int [pk, increment] // auto-increment
  username string [not null]
  email string [not null, unique]
  hashedPassword string [not null, unique]
  about string
  groupOneId integer
  groupTwoId integer
  groupThreeId integer
  avatarUrl string
}
Table groups {
  id integer [pk, not null]
  name string [not null]
  description text [not null]
  location string [not null]
  avatarUrl string
  startDate datetime [not null]
  recruiting bool [not null]
}
Table event {
  startDate datetime [not null]
  endDate datetime [not null]
  location string [not null]
  groupId integer [not null]
}

ref: users.groupOneId < groups.id
ref: users.groupTwoId < groups.id
ref: users.groupThreeId < groups.id

ref: event.groupId < groups.id
```

# API Routes

## User
* `GET /users` - Return all users.
* `GET /users/:id` - Returns the data for one user
* `POST /users` - Create a new user.
* `POST /users/login` - Log in the user.
* `POST /users/logout` - Logs out the user.
* `PATCH /users/` - Update a user.
* `DELETE /users/:id/` - Delete a user.

