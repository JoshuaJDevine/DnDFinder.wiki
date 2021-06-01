# Database Schema

[Schema on dbdiagram.io](https://dbdiagram.io/d/60b69f02b29a09603d178a7d)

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

## Auth
* `GET /api/auth/` - Returns the data for a logged in user.
* `POST /api/auth/login` - Logs in a user.
* `POST /api/auth/signup` - Signup a new user.
* `DELETE /users/:id/` - Delete a user.

## User
* `GET api/users` - Return all users.
* `GET api/users/:id` - Returns the data for one user.
* `PUT api/users/:id` - Update the data for one user.
* `DELETE api/users/:id - Delete one user.

## Group
* `GET api/groups` - Return all groups.
* `GET api/group/:id` - Return the data for one group.
* `PUT api/group/:id` - Update the data for one group.
* `DELETE api/group/:id - Delete one group.

## Event
* `GET api/events` - Return all events.
* `GET api/event/:id` - Return the data for one event.
* `PUT api/event/:id` - Update the data for one event.
* `DELETE api/event/:id` - Delete one event.


