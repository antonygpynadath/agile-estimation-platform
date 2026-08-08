# 17. Data Dictionary

This section serves as the authoritative reference for all database entities and columns.

---

# 17.1 User

| Column     | Type         | Nullable | Default           | Description           |
| ---------- | ------------ | -------- | ----------------- | --------------------- |
| id         | UUID         | No       | gen_random_uuid() | Primary key           |
| name       | VARCHAR(100) | No       | —                 | Display name          |
| email      | VARCHAR(255) | Yes      | NULL              | Registered user email |
| avatar_url | TEXT         | Yes      | NULL              | Profile image         |
| is_guest   | BOOLEAN      | No       | FALSE             | Guest account flag    |
| created_at | TIMESTAMPTZ  | No       | NOW()             | Creation timestamp    |
| updated_at | TIMESTAMPTZ  | No       | NOW()             | Last update           |
| deleted_at | TIMESTAMPTZ  | Yes      | NULL              | Soft delete           |
| created_by | UUID         | Yes      | NULL              | Audit                 |
| updated_by | UUID         | Yes      | NULL              | Audit                 |
| deleted_by | UUID         | Yes      | NULL              | Audit                 |

---

# 17.2 UserAuth

| Column           | Type          | Nullable | Description        |
| ---------------- | ------------- | -------- | ------------------ |
| id               | UUID          | No       | Primary key        |
| user_id          | UUID          | No       | FK → User          |
| provider         | auth_provider | No       | EMAIL / GOOGLE     |
| provider_user_id | VARCHAR(255)  | Yes      | Google subject ID  |
| password_hash    | TEXT          | Yes      | BCrypt/Argon2 hash |
| created_at       | TIMESTAMPTZ   | No       | Created            |
| updated_at       | TIMESTAMPTZ   | No       | Updated            |

---

# 17.3 Project

| Column                   | Type         | Nullable | Description    |
| ------------------------ | ------------ | -------- | -------------- |
| id                       | UUID         | No       | Primary key    |
| name                     | VARCHAR(150) | No       | Project name   |
| slug                     | VARCHAR(150) | No       | URL identifier |
| description              | TEXT         | Yes      | Description    |
| default_voting_preset_id | UUID         | Yes      | Default preset |
| created_at               | TIMESTAMPTZ  | No       | Created        |
| updated_at               | TIMESTAMPTZ  | No       | Updated        |
| deleted_at               | TIMESTAMPTZ  | Yes      | Soft delete    |
| created_by               | UUID         | Yes      | Audit          |
| updated_by               | UUID         | Yes      | Audit          |
| deleted_by               | UUID         | Yes      | Audit          |

---

# 17.4 ProjectMember

| Column     | Type        | Nullable | Description                     |
| ---------- | ----------- | -------- | ------------------------------- |
| id         | UUID        | No       | Primary key                     |
| project_id | UUID        | No       | FK → Project                    |
| user_id    | UUID        | No       | FK → User                       |
| role       | role        | No       | OWNER / ADMIN / MEMBER / VIEWER |
| joined_at  | TIMESTAMPTZ | No       | Joined                          |
| created_at | TIMESTAMPTZ | No       | Created                         |
| updated_at | TIMESTAMPTZ | No       | Updated                         |
| deleted_at | TIMESTAMPTZ | Yes      | Soft delete                     |

---

# 17.5 Room

| Column         | Type         | Nullable | Description                   |
| -------------- | ------------ | -------- | ----------------------------- |
| id             | UUID         | No       | Primary key                   |
| project_id     | UUID         | Yes      | Nullable for standalone rooms |
| active_task_id | UUID         | Yes      | Current task being estimated  |
| name           | VARCHAR(150) | No       | Room name                     |
| slug           | VARCHAR(150) | No       | URL identifier                |
| description    | TEXT         | Yes      | Description                   |
| created_at     | TIMESTAMPTZ  | No       | Created                       |
| updated_at     | TIMESTAMPTZ  | No       | Updated                       |
| deleted_at     | TIMESTAMPTZ  | Yes      | Soft delete                   |
| created_by     | UUID         | Yes      | Audit                         |
| updated_by     | UUID         | Yes      | Audit                         |
| deleted_by     | UUID         | Yes      | Audit                         |

---

# 17.6 RoomSettings

| Column             | Type        | Nullable | Description           |
| ------------------ | ----------- | -------- | --------------------- |
| room_id            | UUID        | No       | PK & FK → Room        |
| allow_guest_users  | BOOLEAN     | No       | Guest access          |
| voting_preset_type | preset_type | No       | GLOBAL / CUSTOM       |
| voting_preset_id   | UUID        | Yes      | FK → VotingPreset     |
| custom_preset_id   | UUID        | Yes      | FK → RoomCustomPreset |
| created_at         | TIMESTAMPTZ | No       | Created               |
| updated_at         | TIMESTAMPTZ | No       | Updated               |

---

# 17.7 RoomMember

| Column        | Type        | Nullable | Description      |
| ------------- | ----------- | -------- | ---------------- |
| id            | UUID        | No       | Primary key      |
| room_id       | UUID        | No       | FK → Room        |
| user_id       | UUID        | No       | FK → User        |
| role          | role        | Yes      | Override role    |
| role_override | BOOLEAN     | No       | Override enabled |
| joined_at     | TIMESTAMPTZ | No       | Joined           |
| created_at    | TIMESTAMPTZ | No       | Created          |
| updated_at    | TIMESTAMPTZ | No       | Updated          |
| deleted_at    | TIMESTAMPTZ | Yes      | Soft delete      |

---

# 17.8 Task

| Column        | Type         | Nullable | Description     |
| ------------- | ------------ | -------- | --------------- |
| id            | UUID         | No       | Primary key     |
| room_id       | UUID         | No       | FK → Room       |
| title         | VARCHAR(250) | No       | Task title      |
| description   | TEXT         | Yes      | Task details    |
| story_link    | TEXT         | Yes      | External link   |
| assignee_id   | UUID         | Yes      | FK → User       |
| status        | task_status  | No       | Workflow status |
| display_order | INTEGER      | No       | UI ordering     |
| created_at    | TIMESTAMPTZ  | No       | Created         |
| updated_at    | TIMESTAMPTZ  | No       | Updated         |
| deleted_at    | TIMESTAMPTZ  | Yes      | Soft delete     |
| created_by    | UUID         | Yes      | Audit           |
| updated_by    | UUID         | Yes      | Audit           |
| deleted_by    | UUID         | Yes      | Audit           |

---

# 17.9 VoteSession

| Column       | Type        | Nullable | Description          |
| ------------ | ----------- | -------- | -------------------- |
| id           | UUID        | No       | Primary key          |
| task_id      | UUID        | No       | FK → Task            |
| is_revealed  | BOOLEAN     | No       | Reveal state         |
| started_at   | TIMESTAMPTZ | No       | Voting started       |
| revealed_at  | TIMESTAMPTZ | Yes      | Reveal timestamp     |
| completed_at | TIMESTAMPTZ | Yes      | Completion timestamp |
| cleared_at   | TIMESTAMPTZ | Yes      | Last reset           |
| created_at   | TIMESTAMPTZ | No       | Created              |
| updated_at   | TIMESTAMPTZ | No       | Updated              |

---

# 17.10 Vote

| Column          | Type        | Nullable | Description      |
| --------------- | ----------- | -------- | ---------------- |
| id              | UUID        | No       | Primary key      |
| vote_session_id | UUID        | No       | FK → VoteSession |
| user_id         | UUID        | No       | FK → User        |
| vote_value      | VARCHAR(20) | No       | Selected value   |
| voted_at        | TIMESTAMPTZ | No       | Timestamp        |

---

# 17.11 VotingPreset

| Column      | Type         | Nullable | Description |
| ----------- | ------------ | -------- | ----------- |
| id          | UUID         | No       | Primary key |
| name        | VARCHAR(100) | No       | Preset name |
| description | TEXT         | Yes      | Description |
| created_at  | TIMESTAMPTZ  | No       | Created     |

---

# 17.12 VotingPresetValue

| Column     | Type        | Nullable | Description       |
| ---------- | ----------- | -------- | ----------------- |
| id         | UUID        | No       | Primary key       |
| preset_id  | UUID        | No       | FK → VotingPreset |
| value      | VARCHAR(20) | No       | Display value     |
| sort_order | INTEGER     | No       | Ordering          |

---

# 17.13 RoomCustomPreset

| Column  | Type         | Nullable | Description |
| ------- | ------------ | -------- | ----------- |
| id      | UUID         | No       | Primary key |
| room_id | UUID         | No       | FK → Room   |
| name    | VARCHAR(100) | No       | Preset name |

---

# 17.14 RoomCustomPresetValue

| Column           | Type        | Nullable | Description           |
| ---------------- | ----------- | -------- | --------------------- |
| id               | UUID        | No       | Primary key           |
| custom_preset_id | UUID        | No       | FK → RoomCustomPreset |
| value            | VARCHAR(20) | No       | Display value         |
| sort_order       | INTEGER     | No       | Ordering              |

---

# 17.15 Label

| Column     | Type         | Nullable | Description    |
| ---------- | ------------ | -------- | -------------- |
| id         | UUID         | No       | Primary key    |
| project_id | UUID         | Yes      | FK → Project   |
| room_id    | UUID         | Yes      | FK → Room      |
| name       | VARCHAR(100) | No       | Label name     |
| colour     | VARCHAR(20)  | No       | Display colour |
| created_at | TIMESTAMPTZ  | No       | Created        |
| updated_at | TIMESTAMPTZ  | No       | Updated        |
| deleted_at | TIMESTAMPTZ  | Yes      | Soft delete    |

---

# 17.16 TaskLabel

| Column   | Type | Nullable | Description |
| -------- | ---- | -------- | ----------- |
| task_id  | UUID | No       | FK → Task   |
| label_id | UUID | No       | FK → Label  |

---

# 17.17 Invitation

| Column       | Type              | Nullable | Description       |
| ------------ | ----------------- | -------- | ----------------- |
| id           | UUID              | No       | Primary key       |
| email        | VARCHAR(255)      | No       | Invitee email     |
| project_id   | UUID              | Yes      | FK → Project      |
| room_id      | UUID              | Yes      | FK → Room         |
| role         | role              | No       | Assigned role     |
| status       | invitation_status | No       | Invitation status |
| invited_by   | UUID              | No       | FK → User         |
| created_at   | TIMESTAMPTZ       | No       | Created           |
| responded_at | TIMESTAMPTZ       | Yes      | Accepted/Rejected |

---

# 17.18 ShareLink

| Column        | Type        | Nullable | Description       |
| ------------- | ----------- | -------- | ----------------- |
| id            | UUID        | No       | Primary key       |
| room_id       | UUID        | No       | FK → Room         |
| token         | UUID        | No       | Public join token |
| password_hash | TEXT        | No       | Hashed password   |
| is_enabled    | BOOLEAN     | No       | Active status     |
| created_by    | UUID        | No       | FK → User         |
| created_at    | TIMESTAMPTZ | No       | Created           |
