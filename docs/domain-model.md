# 7. Domain Model

## 7.1 Domain Overview

The Agile Estimation Tool consists of six primary business domains.

```
Identity
│
├── User
├── UserAuth
└── Authentication

Project Management
│
├── Project
├── ProjectMember
└── Project Labels

Room Management
│
├── Room
├── RoomMember
├── ShareLink
└── Invitation

Planning
│
├── Task
├── TaskLabel
└── VoteSession

Voting
│
├── Vote
├── VotingPreset
├── VotingPresetValue
├── RoomCustomPreset
└── RoomCustomPresetValue

Metadata
│
└── Label
```

Each domain is independent and communicates through foreign key relationships.

The database follows a highly normalised design to minimise duplicated data and simplify future feature additions.

---

# 7.2 Entity Overview

The application consists of the following entities.

| Entity                | Purpose                                                      |
| --------------------- | ------------------------------------------------------------ |
| User                  | Represents every participant in the system, including guests |
| UserAuth              | Stores authentication methods for registered users           |
| Project               | Groups multiple rooms                                        |
| ProjectMember         | Stores project membership and roles                          |
| Room                  | Represents a Planning Poker room                             |
| RoomMember            | Stores room membership and room-specific role overrides      |
| Task                  | Work item being estimated                                    |
| VoteSession           | Represents the active estimation session for a task          |
| Vote                  | Stores a participant's current vote                          |
| VotingPreset          | Global reusable voting scales                                |
| VotingPresetValue     | Values belonging to a global preset                          |
| RoomCustomPreset      | Room-specific custom voting scale                            |
| RoomCustomPresetValue | Values belonging to a room custom preset                     |
| Label                 | Labels scoped to either a Project or Room                    |
| TaskLabel             | Many-to-many relationship between Tasks and Labels           |
| Invitation            | Email invitation for projects or rooms                       |
| ShareLink             | Password-protected room access                               |

---

# 7.3 Domain Responsibilities

## Identity Domain

Responsible for participant identity.

Includes:

- Registered users
- Guest users
- Authentication providers

This domain has no knowledge of Projects or Rooms.

Its responsibility ends once a participant has been identified.

---

## Project Domain

Responsible for organising estimation work.

Responsibilities include:

- Project creation
- Membership
- Project roles
- Project labels

Projects never contain business logic related to voting.

---

## Room Domain

The Room is the core collaborative unit.

Responsibilities:

- Membership
- Tasks
- Labels
- Invitations
- Share links
- Voting configuration

Rooms may exist independently or belong to a project.

---

## Planning Domain

Responsible for estimation work.

Contains:

- Tasks
- Task Labels
- Vote Session

Tasks do not directly store votes.

Instead, they own a Vote Session.

This separation keeps the design extensible.

---

## Voting Domain

Responsible only for estimation values.

Contains:

- Global voting presets
- Room custom presets
- Vote Session
- Votes

This domain contains no membership information.

---

# 7.4 Why VoteSession Exists

Although every Task currently owns exactly one active voting session, VoteSession is modelled as a separate entity.

Instead of:

```
Task
-----
vote_revealed
vote_started
```

we use

```
Task
    │
    ▼
VoteSession
    │
    ▼
Votes
```

Advantages

- Resetting votes becomes trivial.
- Voting state is isolated.
- Future support for re-estimation requires no schema redesign.
- Voting logic remains separate from task metadata.

Even if the application currently supports only one active session per task, this design keeps responsibilities clean.

---

# 7.5 Membership Model

Membership exists at two independent levels.

```
Project
    │
ProjectMember

Room
    │
RoomMember
```

Project membership grants default access to every room within the project.

Room membership may override the inherited role.

Example

```
Project

Alice
Admin

↓

Room A

Alice
Member
```

Changing Alice's role in Room A affects only Room A.

Her Project role remains Admin.

---

# 7.6 Role Inheritance

Role inheritance follows these rules.

```
Project Role

↓

Inherited

↓

Room Role

↓

Optional Override
```

If no override exists,

the Project role is used.

If an override exists,

the Room role is used.

Overrides never modify the ProjectMember record.

---

# 7.7 Label Model

Labels are stored in a single table.

Every label has a scope.

```
Label

scope_type

PROJECT

or

ROOM
```

Example

```
Project

Backend
Frontend
Sprint-5

Room

Spike
Discussion
Blocked
```

A room belonging to a project can access

- Project labels
- Room labels

This avoids duplication while allowing room-specific categorisation.

---

# 7.8 Voting Presets

Voting presets are also normalised.

```
VotingPreset

↓

VotingPresetValue
```

Example

```
Fibonacci

↓

1
2
3
5
8
13
21
34
55
89
?
☕
```

Room-specific presets are stored separately.

```
Room

↓

RoomCustomPreset

↓

RoomCustomPresetValue
```

A room may use either

- a Global Preset

or

- a Custom Preset

Never both simultaneously.

---

# 7.9 Invitation Model

The application uses a single Invitation entity.

Instead of

```
RoomInvitation

ProjectInvitation
```

the schema stores

```
Invitation

resource_type

ROOM

PROJECT
```

Benefits

- Less duplication
- Simpler APIs
- Easier future expansion
- Shared acceptance workflow

Invitations are only sent via email.

Invitation status may be

- Pending
- Accepted
- Rejected

Invitations never expire automatically.

---

# 7.10 Share Link Model

Anonymous access uses Share Links.

A Share Link belongs only to a Room.

```
Room

↓

ShareLink
```

Properties

- password protected
- enabled/disabled
- reusable
- supports unlimited guest joins

Every guest joining through the same Share Link receives an independent Guest User record.

---

# 7.11 Guest Identity Model

Guest users are treated as lightweight Users.

```
User

is_guest = true

email = NULL
```

No authentication record exists.

Advantages

- One membership model
- One voting model
- One permission model
- No polymorphic foreign keys
- Simpler WebSocket presence
- Simpler vote queries

Guests are first-class participants but cannot authenticate.

### Guest Persistence via localStorage

When the server creates a guest `User` it returns the record UUID in the response.

The client stores this UUID in `localStorage` under the key `guest_user_id`.

On subsequent visits the client reads `guest_user_id` and sends it to the server, allowing the backend to look up the existing guest `User` record by UUID without requiring the display name to be re-entered.

### Guest Conversion

A guest may convert to a registered user at any time.

The client reads `guest_user_id` from `localStorage` and passes the UUID to the conversion API together with registration credentials.

The server:

1. Looks up the `User` by UUID and verifies `is_guest = true`.
2. Updates `is_guest` to `false` and sets `email`.
3. Creates the appropriate `UserAuth` record.

Because the UUID is unchanged, all room memberships, votes, and role assignments carry over automatically.

The client removes `guest_user_id` from `localStorage` after a successful conversion.

---
