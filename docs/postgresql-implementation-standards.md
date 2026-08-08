# 14. PostgreSQL Implementation Standards

This section defines the database standards that should be followed throughout the project.

These standards ensure consistency, readability, and maintainability across all database objects.

---

# 14.1 Primary Keys

All primary keys use UUID version 4 (or PostgreSQL's `gen_random_uuid()`).

Example

```sql
id UUID PRIMARY KEY DEFAULT gen_random_uuid()
```

Benefits

- Globally unique
- Safe for distributed systems
- No sequence contention
- Difficult to enumerate

---

# 14.2 Naming Conventions

## Tables

Use singular nouns.

Examples

```
user
project
room
task
vote
```

Avoid

```
users
projects
tasks
```

---

## Columns

Use `snake_case`.

Examples

```
created_at

updated_at

display_order

password_hash
```

---

## Primary Keys

Always

```
id
```

---

## Foreign Keys

Use

```
<entity>_id
```

Examples

```
project_id

room_id

vote_session_id

user_id
```

---

## Boolean Columns

Use prefixes that clearly express state.

Examples

```
is_guest

is_enabled

is_revealed

role_override
```

---

# 14.3 Enum Naming

Enums should be singular and descriptive.

Recommended enums

```
role

task_status

auth_provider

preset_type

invitation_status
```

Avoid abbreviations.

---

# 14.4 Timestamp Standards

Use

```
TIMESTAMPTZ
```

for every timestamp.

Never use

```
TIMESTAMP
```

Reason

- Handles time zones correctly.
- Stores timestamps consistently.
- Simplifies frontend conversion.

---

# 14.5 Soft Deletes

Business entities use soft deletes.

Example

```
deleted_at TIMESTAMPTZ NULL
deleted_by UUID NULL
```

Queries should always exclude soft-deleted rows unless explicitly requested.

---

# 14.6 Indexing Strategy

Create indexes only where they improve query performance.

Recommended indexes include:

```
email

project_id

room_id

user_id

status

display_order

deleted_at
```

Composite indexes should match common filtering patterns.

Examples

```
(room_id, status)

(room_id, display_order)

(project_id, role)
```

Avoid excessive indexing as it increases write costs.

---

# 14.7 Unique Constraints

Use database constraints wherever possible instead of relying solely on application logic.

Examples

```
(project_id, user_id)

(room_id, user_id)

(task_id)

(vote_session_id, user_id)
```

---

# 14.8 Foreign Key Behaviour

Recommended actions:

| Relationship         | On Delete |
| -------------------- | --------- |
| Project → Room       | RESTRICT  |
| Room → Task          | CASCADE   |
| Task → VoteSession   | CASCADE   |
| VoteSession → Vote   | CASCADE   |
| Task → TaskLabel     | CASCADE   |
| Label → TaskLabel    | CASCADE   |
| User → Vote          | RESTRICT  |
| User → ProjectMember | RESTRICT  |
| User → RoomMember    | RESTRICT  |

Business entities should rarely be physically deleted due to the use of soft deletes.

---

# 14.9 Transactions

Use database transactions for operations that modify multiple related entities.

Examples:

- Create Project + ProjectMember
- Create Room + RoomSettings + RoomMember
- Start Voting
- Reset Votes
- Accept Invitation

This ensures data consistency if any step fails.

---

# 14.10 Optimistic Locking

To prevent accidental overwrites, consider optimistic locking for frequently updated entities such as:

- Task
- RoomSettings
- VoteSession

This can be implemented using:

```
updated_at
```

or

```
version INTEGER
```

---

# 14.11 Migration Guidelines

Schema changes should be additive whenever possible.

Preferred order:

1. Add new column or table.
2. Backfill data if required.
3. Update application code.
4. Remove deprecated objects in a later migration.

Avoid destructive migrations during active development.

---

# 14.12 Data Validation

Validate data at multiple layers.

### Database

- Foreign keys
- Check constraints
- Unique constraints

### Backend

- Business rules
- Permissions
- Input validation

### Frontend

- User experience
- Immediate feedback

---
