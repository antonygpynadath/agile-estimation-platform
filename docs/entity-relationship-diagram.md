# 8. Entity Relationship Diagram

## 8.1 Mermaid ER Diagram

```mermaid
erDiagram

    USER ||--o{ USER_AUTH : authenticates_with

    USER ||--o{ PROJECT_MEMBER : joins
    PROJECT ||--o{ PROJECT_MEMBER : has

    PROJECT ||--o{ ROOM : contains

    USER ||--o{ ROOM_MEMBER : joins
    ROOM ||--o{ ROOM_MEMBER : has

    ROOM ||--o{ TASK : contains

    TASK ||--|| VOTE_SESSION : owns

    VOTE_SESSION ||--o{ VOTE : contains

    USER ||--o{ VOTE : submits

    VOTING_PRESET ||--o{ VOTING_PRESET_VALUE : contains

    ROOM ||--|| ROOM_CUSTOM_PRESET : owns

    ROOM_CUSTOM_PRESET ||--o{ ROOM_CUSTOM_PRESET_VALUE : contains

    ROOM ||--o{ LABEL : owns
    PROJECT ||--o{ LABEL : owns

    TASK ||--o{ TASK_LABEL : has
    LABEL ||--o{ TASK_LABEL : assigned_to

    ROOM ||--o{ SHARE_LINK : exposes

    ROOM ||--o{ INVITATION : receives
    PROJECT ||--o{ INVITATION : receives
```

---

# 8.2 Relationship Summary

## User

Relationships

- has many authentication providers
- belongs to many projects
- belongs to many rooms
- submits many votes

---

## Project

Relationships

- has many members
- has many rooms
- has many labels
- has many invitations

---

## Room

Relationships

- belongs to zero or one project
- has many members
- has many tasks
- has one active voting configuration
- has many labels
- has many share links
- has many invitations

---

## Task

Relationships

- belongs to one room
- owns one Vote Session
- has many Labels

---

## Vote Session

Relationships

- belongs to one Task
- contains many Votes

---

## Vote

Relationships

- belongs to one Vote Session
- belongs to one User

---

## Label

Relationships

- belongs to either
  - Project
  - Room
- assigned to many Tasks

---

## Invitation

Relationships

- belongs to either
  - Room
  - Project

---

## ShareLink

Relationships

- belongs to one Room

---

# 8.3 Cardinality Rules

| Relationship            | Cardinality |
| ----------------------- | ----------- |
| User → UserAuth         | 1 : Many    |
| Project → Room          | 1 : Many    |
| Room → Task             | 1 : Many    |
| Task → VoteSession      | 1 : 1       |
| VoteSession → Vote      | 1 : Many    |
| User → Vote             | 1 : Many    |
| Room → ShareLink        | 1 : Many    |
| Room → RoomMember       | 1 : Many    |
| Project → ProjectMember | 1 : Many    |
| Room → Label            | 1 : Many    |
| Project → Label         | 1 : Many    |
| Task → TaskLabel        | 1 : Many    |

---

**End of Part 2**

---
