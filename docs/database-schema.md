# 9. Database Schema Specification

This section defines the first set of core database tables.

Each table includes:

- Purpose
- Columns
- Constraints
- Relationships
- Recommended Indexes
- Soft Delete Strategy
- Design Notes

All tables follow these conventions unless otherwise stated.

## Standard Audit Columns

Every business table should include:

| Column     | Type             | Description                      |
| ---------- | ---------------- | -------------------------------- |
| created_at | TIMESTAMPTZ      | Record creation timestamp        |
| updated_at | TIMESTAMPTZ      | Last update timestamp            |
| deleted_at | TIMESTAMPTZ NULL | Soft delete timestamp            |
| created_by | UUID NULL        | User who created the record      |
| updated_by | UUID NULL        | User who last updated the record |
| deleted_by | UUID NULL        | User who deleted the record      |

---

# 9.1 User

## Purpose

Represents every participant within the application.

A User may be:

- Registered User
- Guest User

This table stores profile information only.

Authentication credentials are stored separately.

---

## Columns

| Column     | Type         | Nullable | Notes                   |
| ---------- | ------------ | -------- | ----------------------- |
| id         | UUID         | No       | Primary Key             |
| name       | VARCHAR(100) | No       | Display name            |
| email      | VARCHAR(255) | Yes      | NULL for guests         |
| avatar_url | TEXT         | Yes      | Avatar image URL        |
| is_guest   | BOOLEAN      | No       | Default FALSE           |
| created_at | TIMESTAMPTZ  | No       |                         |
| updated_at | TIMESTAMPTZ  | No       |                         |
| deleted_at | TIMESTAMPTZ  | Yes      |                         |
| created_by | UUID         | Yes      | Self-reference optional |
| updated_by | UUID         | Yes      |                         |
| deleted_by | UUID         | Yes      |                         |

---

## Constraints

Primary Key

```
PK(id)
```

Unique

```
UNIQUE(email)
WHERE email IS NOT NULL
```

Check Constraint

```
Guest users

↓

email must be NULL
```

```
Registered users

↓

email must NOT be NULL
```

---

## Relationships

User

↓

UserAuth

1 : Many

---

User

↓

ProjectMember

1 : Many

---

User

↓

RoomMember

1 : Many

---

User

↓

Vote

1 : Many

---

## Indexes

```
PK(id)

UNIQUE(email)

INDEX(is_guest)

INDEX(deleted_at)
```

---

## Design Notes

Guests are stored in the same table as registered users.

This ensures every participant has exactly one identifier.

No table should require separate user_id and guest_id columns.

---

# 9.2 UserAuth

## Purpose

Stores authentication methods for registered users.

A user may authenticate using:

- EMAIL
- GOOGLE

A guest user never has a UserAuth record.

---

## Columns

| Column           | Type          |
| ---------------- | ------------- |
| id               | UUID          |
| user_id          | UUID          |
| provider         | AUTH_PROVIDER |
| provider_user_id | VARCHAR(255)  |
| password_hash    | TEXT          |
| created_at       | TIMESTAMPTZ   |
| updated_at       | TIMESTAMPTZ   |

---

## Column Rules

EMAIL

```
password_hash

Required

provider_user_id = NULL
```

GOOGLE

```
provider_user_id

Required

password_hash = NULL
```

---

## Constraints

```
FK(user_id)

→ User(id)
```

Composite Unique

```
(user_id, provider)
```

Unique

```
(provider, provider_user_id)
WHERE provider_user_id IS NOT NULL
```

---

## Indexes

```
INDEX(user_id)

INDEX(provider)

UNIQUE(provider, provider_user_id)
```

---

## Design Notes

Never store:

- Google Access Token
- Refresh Token
- OAuth Session

Store only the provider's permanent identifier.

---

# 9.3 Project

## Purpose

Represents a logical collection of estimation rooms.

Projects exist only for organisation.

Projects do not own estimation logic.

---

## Columns

| Column                   | Type         |
| ------------------------ | ------------ |
| id                       | UUID         |
| name                     | VARCHAR(150) |
| description              | TEXT         |
| owner_id                 | UUID         |
| default_voting_preset_id | UUID         |
| created_at               | TIMESTAMPTZ  |
| updated_at               | TIMESTAMPTZ  |
| deleted_at               | TIMESTAMPTZ  |
| created_by               | UUID         |
| updated_by               | UUID         |
| deleted_by               | UUID         |

---

## Constraints

```
FK(owner_id)

→ User(id)
```

```
FK(default_voting_preset_id)

→ VotingPreset(id)
```

---

## Relationships

Project

↓

ProjectMember

1 : Many

---

Project

↓

Room

1 : Many

---

Project

↓

Label

1 : Many

---

Project

↓

Invitation

1 : Many

---

## Indexes

```
PK(id)

INDEX(owner_id)

INDEX(default_voting_preset_id)

INDEX(deleted_at)
```

---

## Business Rules

- Only authenticated users may own projects.
- Projects cannot contain projects.
- Rooms cannot be moved between projects.

---

# 9.4 ProjectMember

## Purpose

Stores authenticated users participating in a project.

Guests can never become Project Members.

---

## Columns

| Column     | Type         |
| ---------- | ------------ |
| id         | UUID         |
| project_id | UUID         |
| user_id    | UUID         |
| role       | PROJECT_ROLE |
| joined_at  | TIMESTAMPTZ  |
| created_at | TIMESTAMPTZ  |
| updated_at | TIMESTAMPTZ  |
| deleted_at | TIMESTAMPTZ  |

---

## Constraints

Foreign Keys

```
project_id

↓

Project
```

```
user_id

↓

User
```

Composite Unique

```
(project_id, user_id)
```

---

## Relationships

Project

↓

ProjectMember

Many

---

User

↓

ProjectMember

Many

---

## Indexes

```
INDEX(project_id)

INDEX(user_id)

INDEX(role)

UNIQUE(project_id, user_id)
```

---

## Business Rules

Exactly one Owner must exist per project.

Owner cannot leave the project until ownership is transferred.

Guests cannot be inserted into ProjectMember.

---

# 9.5 Room

## Purpose

Represents an estimation room.

A room may exist:

- Independently
- Inside a Project

Rooms are immutable with respect to project ownership.

---

## Columns

| Column             | Type         |
| ------------------ | ------------ |
| id                 | UUID         |
| project_id         | UUID NULL    |
| name               | VARCHAR(150) |
| description        | TEXT         |
| owner_id           | UUID         |
| voting_preset_type | PRESET_TYPE  |
| voting_preset_id   | UUID NULL    |
| custom_preset_id   | UUID NULL    |
| reveal_votes       | BOOLEAN      |
| created_at         | TIMESTAMPTZ  |
| updated_at         | TIMESTAMPTZ  |
| deleted_at         | TIMESTAMPTZ  |
| created_by         | UUID         |
| updated_by         | UUID         |
| deleted_by         | UUID         |

---

## Voting Configuration

Global Preset

```
preset_type

↓

GLOBAL

↓

voting_preset_id
```

Custom Preset

```
preset_type

↓

CUSTOM

↓

custom_preset_id
```

Exactly one preset reference must exist.

---

## Constraints

```
FK(project_id)

→ Project
```

```
FK(owner_id)

→ User
```

```
FK(voting_preset_id)

→ VotingPreset
```

```
FK(custom_preset_id)

→ RoomCustomPreset
```

---

## Check Constraints

```
GLOBAL

↓

custom_preset_id NULL
```

```
CUSTOM

↓

voting_preset_id NULL
```

---

## Relationships

Room

↓

Tasks

1 : Many

---

Room

↓

Members

1 : Many

---

Room

↓

Share Links

1 : Many

---

Room

↓

Labels

1 : Many

---

Room

↓

Invitations

1 : Many

---

## Indexes

```
INDEX(project_id)

INDEX(owner_id)

INDEX(voting_preset_id)

INDEX(custom_preset_id)

INDEX(deleted_at)
```

---

## Business Rules

A room cannot change projects after creation.

Application logic should reject any update to project_id.

---

# 9.6 RoomMember

## Purpose

Represents every participant in a room.

Participants include:

- Registered users
- Guest users

The table also stores room-specific role overrides.

---

## Columns

| Column                 | Type        |
| ---------------------- | ----------- |
| id                     | UUID        |
| room_id                | UUID        |
| user_id                | UUID        |
| role                   | ROOM_ROLE   |
| inherited_from_project | BOOLEAN     |
| joined_at              | TIMESTAMPTZ |
| created_at             | TIMESTAMPTZ |
| updated_at             | TIMESTAMPTZ |
| deleted_at             | TIMESTAMPTZ |

---

## Relationships

Room

↓

RoomMember

Many

---

User

↓

RoomMember

Many

---

## Constraints

Foreign Keys

```
room_id

↓

Room
```

```
user_id

↓

User
```

Composite Unique

```
(room_id, user_id)
```

---

## Role Resolution

When entering a room:

```
Project Member?

↓

YES

↓

Create inherited RoomMember
```

Later

```
Admin changes role

↓

Update RoomMember.role

↓

Set inherited_from_project = FALSE
```

The ProjectMember record is never modified.

---

## Indexes

```
INDEX(room_id)

INDEX(user_id)

INDEX(role)

UNIQUE(room_id, user_id)
```

---

## Business Rules

Guests always enter with:

```
Viewer
```

Only an Owner or Admin may promote a guest.

Room-specific members are allowed even when the user is not a Project Member.

Exactly one Owner must exist in every room.

---

# 9.7 Summary of Core Relationships

```
User
 │
 ├──────────────┐
 │              │
 ▼              ▼
UserAuth   ProjectMember
                │
                ▼
             Project
                │
                ▼
              Room
                │
                ▼
           RoomMember
```

This completes the identity, authentication, project, and room management layer.

The remaining sections will build on these entities without altering their structure.

---

**End of Part 3**

---
