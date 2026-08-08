# 10. Planning & Voting Schema

This section defines the entities responsible for task estimation.

These entities are intentionally separated from Room management to isolate estimation logic.

The Planning domain consists of:

- RoomSettings
- Task
- VoteSession
- Vote
- VotingPreset
- VotingPresetValue
- RoomCustomPreset
- RoomCustomPresetValue
- Label
- TaskLabel
- Invitation
- ShareLink

---

# 10.1 RoomSettings

## Purpose

Stores all configurable settings for a Room.

Separating settings from the Room table prevents the Room entity from growing as additional configuration options are introduced.

Relationship

```
Room

↓

RoomSettings

1 : 1
```

---

## Columns

| Column             | Type         |
| ------------------ | ------------ |
| room_id            | UUID (PK/FK) |
| allow_guest_users  | BOOLEAN      |
| voting_preset_type | PRESET_TYPE  |
| voting_preset_id   | UUID NULL    |
| custom_preset_id   | UUID NULL    |
| created_at         | TIMESTAMPTZ  |
| updated_at         | TIMESTAMPTZ  |

---

## Constraints

Exactly one preset must be configured.

If

```
preset_type = GLOBAL
```

then

```
custom_preset_id = NULL
```

If

```
preset_type = CUSTOM
```

then

```
voting_preset_id = NULL
```

---

# 10.2 Task

## Purpose

Represents a work item being estimated.

A task always belongs to exactly one Room.

---

## Columns

| Column        | Type         |
| ------------- | ------------ |
| id            | UUID         |
| room_id       | UUID         |
| title         | VARCHAR(250) |
| description   | TEXT NULL    |
| story_link    | TEXT NULL    |
| assignee_id   | UUID NULL    |
| status        | TASK_STATUS  |
| display_order | INTEGER      |
| created_at    | TIMESTAMPTZ  |
| updated_at    | TIMESTAMPTZ  |
| deleted_at    | TIMESTAMPTZ  |
| created_by    | UUID         |
| updated_by    | UUID         |
| deleted_by    | UUID         |

---

## Relationships

Task

↓

VoteSession

1 : 1

Task

↓

TaskLabel

1 : Many

---

## Business Rules

- Every task belongs to one room.
- Every task owns exactly one VoteSession.
- Only one task in a room may have status `VOTING`.
- Tasks are ordered using `display_order`.

---

## Recommended Constraints

Composite Index

```
(room_id, display_order)
```

Composite Index

```
(room_id, status)
```

---

# 10.3 VoteSession

## Purpose

Represents the current estimation session for a Task.

VoteSession contains the runtime state of estimation.

---

## Columns

| Column       | Type             |
| ------------ | ---------------- |
| id           | UUID             |
| task_id      | UUID             |
| is_revealed  | BOOLEAN          |
| started_at   | TIMESTAMPTZ      |
| revealed_at  | TIMESTAMPTZ NULL |
| completed_at | TIMESTAMPTZ NULL |
| cleared_at   | TIMESTAMPTZ NULL |
| created_at   | TIMESTAMPTZ      |
| updated_at   | TIMESTAMPTZ      |

---

## Relationships

VoteSession

↓

Votes

1 : Many

---

## Business Rules

- One VoteSession per Task.
- Clearing votes deletes all Vote records for that session.
- Vote history is not retained.

---

# 10.4 Vote

## Purpose

Stores a participant's current vote.

---

## Columns

| Column          | Type        |
| --------------- | ----------- |
| id              | UUID        |
| vote_session_id | UUID        |
| user_id         | UUID        |
| vote_value      | VARCHAR(20) |
| voted_at        | TIMESTAMPTZ |

---

## Constraints

Unique

```
(vote_session_id, user_id)
```

One participant may vote only once per session.

Updating a vote replaces the previous value.

---

# 10.5 VotingPreset

## Purpose

Reusable estimation scales.

Examples

- Fibonacci
- Sequential
- T-Shirt

---

## Columns

| Column      | Type         |
| ----------- | ------------ |
| id          | UUID         |
| name        | VARCHAR(100) |
| description | TEXT NULL    |
| created_at  | TIMESTAMPTZ  |

---

# 10.6 VotingPresetValue

## Purpose

Stores values belonging to a reusable preset.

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
?
☕
```

---

## Columns

| Column     | Type        |
| ---------- | ----------- |
| id         | UUID        |
| preset_id  | UUID        |
| value      | VARCHAR(20) |
| sort_order | INTEGER     |

---

# 10.7 RoomCustomPreset

## Purpose

Stores a room-specific voting scale.

Each room may own at most one custom preset.

---

## Columns

| Column  | Type         |
| ------- | ------------ |
| id      | UUID         |
| room_id | UUID         |
| name    | VARCHAR(100) |

---

# 10.8 RoomCustomPresetValue

## Columns

| Column           | Type        |
| ---------------- | ----------- |
| id               | UUID        |
| custom_preset_id | UUID        |
| value            | VARCHAR(20) |
| sort_order       | INTEGER     |

---

# 10.9 Label

## Purpose

Stores labels that can be attached to tasks.

A label belongs to either:

- a Project
- a Room

---

## Columns

| Column     | Type         |
| ---------- | ------------ |
| id         | UUID         |
| project_id | UUID NULL    |
| room_id    | UUID NULL    |
| name       | VARCHAR(100) |
| colour     | VARCHAR(20)  |
| created_at | TIMESTAMPTZ  |
| updated_at | TIMESTAMPTZ  |
| deleted_at | TIMESTAMPTZ  |

---

## Constraints

Exactly one of the following must be populated:

```
project_id
```

or

```
room_id
```

Never both.

---

# 10.10 TaskLabel

## Purpose

Many-to-many mapping between Tasks and Labels.

---

## Columns

| Column   | Type |
| -------- | ---- |
| task_id  | UUID |
| label_id | UUID |

---

## Constraint

Unique

```
(task_id, label_id)
```

---

# 10.11 Invitation

## Purpose

Stores email invitations for Rooms and Projects.

---

## Columns

| Column       | Type              |
| ------------ | ----------------- |
| id           | UUID              |
| email        | VARCHAR(255)      |
| project_id   | UUID NULL         |
| room_id      | UUID NULL         |
| role         | ROLE              |
| status       | INVITATION_STATUS |
| invited_by   | UUID              |
| created_at   | TIMESTAMPTZ       |
| responded_at | TIMESTAMPTZ NULL  |

---

## Constraints

Exactly one of:

```
project_id
```

or

```
room_id
```

must be populated.

---

# 10.12 ShareLink

## Purpose

Allows anonymous users to join a Room.

---

## Columns

| Column        | Type        |
| ------------- | ----------- |
| id            | UUID        |
| room_id       | UUID        |
| token         | UUID        |
| password_hash | TEXT        |
| is_enabled    | BOOLEAN     |
| created_by    | UUID        |
| created_at    | TIMESTAMPTZ |

---

## Business Rules

- Passwords are stored as hashes.
- Multiple guests may use the same link.
- Disabling the link immediately prevents new guest joins.
- Existing guests remain in the room.

---

# 10.13 Updated Domain Model

```
Room
 │
 ├── RoomSettings
 ├── Members
 ├── Tasks
 │      │
 │      └── VoteSession
 │              │
 │              └── Votes
 │
 ├── Labels
 ├── Invitations
 └── ShareLinks
```

This completes the Planning and Voting domain and finalises the database schema.

---
