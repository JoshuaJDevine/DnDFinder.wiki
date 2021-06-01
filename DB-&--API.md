# DB Schema
[Schema on Dbdiagram.io](https://dbdiagram.io/d/60b69f02b29a09603d178a7d)

![Schema image](https://i.imgur.com/d399aNE.png)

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

# API-Routes

## User
* `GET api/users` - Return all users.
* `GET api/users/:id` - Return user data for a single user.
* `PUT api/users/:id - Edit the information for a single user.
* `DELETE api/users/:id - Delete a single user.
* `GET api/auth` - Returns the information for the logged in user
* `POST /api/auth/signup` - Signs a new user up
* `POST /api/auth/login` - Logs in a user
* `DELETE /api/auth/` - Logs out a user


## Group
* `GET /groups` - Return all groups.
* `GET /groups/:id` - Return a single group.
* `POST /groups` - Create a new group.
* `PUT /groups/:id/` - Update a single group.
* `DELETE /groups/:id/` - Delete a single group.

## Event
* `GET /events` - Return all events.
* `GET /groups/:id` - Return a single event.
* `POST /groups` - Create a new event.
* `PUT /groups/:id/` - Update a single event.
* `DELETE /groups/:id/` - Delete a single event.