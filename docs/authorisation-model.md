# 11. Authorisation Model

## 11.1 Overview

The application uses Role-Based Access Control (RBAC).

Permissions are not assigned directly to users.

Permissions are granted through roles.

```
User

↓

ProjectMember / RoomMember

↓

Role

↓

Permissions

↓

Allowed Action
```

The implementation should expose permissions as capability strings.

This allows backend middleware to perform permission checks consistently.

Example

```
requirePermission("room.vote.reveal")
```

rather than checking individual roles throughout the codebase.

---

# 11.2 Roles

The system defines a single Role enumeration.

| Role   |
| ------ |
| OWNER  |
| ADMIN  |
| MEMBER |
| VIEWER |

These roles are used in both Projects and Rooms.

Room roles inherit from Project roles unless explicitly overridden.

---

# 11.3 Permission Catalogue

## Project

```
project.create

project.update

project.delete

project.view

project.member.invite

project.member.remove

project.member.role.update

project.label.create

project.label.update

project.label.delete
```

---

## Room

```
room.create

room.update

room.delete

room.view

room.settings.update

room.member.invite

room.member.remove

room.member.role.update

room.sharelink.create

room.sharelink.disable

room.sharelink.update
```

---

## Tasks

```
room.task.create

room.task.update

room.task.delete

room.task.archive

room.task.restore

room.task.reorder

room.task.startVoting

room.task.complete
```

---

## Voting

```
room.vote.cast

room.vote.reveal

room.vote.reset

room.vote.viewResults
```

---

## Labels

```
label.create

label.update

label.delete
```

---

# 11.4 Permission Matrix

## Project Permissions

| Capability     | Owner | Admin | Member | Viewer |
| -------------- | :---: | :---: | :----: | :----: |
| View Project   |   ✓   |   ✓   |   ✓    |   ✓    |
| Update Project |   ✓   |   ✓   |   ✗    |   ✗    |
| Delete Project |   ✓   |   ✗   |   ✗    |   ✗    |
| Invite Members |   ✓   |   ✓   |   ✗    |   ✗    |
| Remove Members |   ✓   |   ✓   |   ✗    |   ✗    |
| Change Roles   |   ✓   |  ✓\*  |   ✗    |   ✗    |
| Create Labels  |   ✓   |   ✓   |   ✗    |   ✗    |
| Edit Labels    |   ✓   |   ✓   |   ✗    |   ✗    |

\* Admins cannot change the Owner's role.

---

## Room Permissions

| Capability      | Owner | Admin | Member | Viewer | Guest |
| --------------- | :---: | :---: | :----: | :----: | :---: |
| View Room       |   ✓   |   ✓   |   ✓    |   ✓    |   ✓   |
| Create Task     |   ✓   |   ✓   |   ✓    |   ✗    |   ✗   |
| Edit Task       |   ✓   |   ✓   |   ✓    |   ✗    |   ✗   |
| Delete Task     |   ✓   |   ✓   |   ✗    |   ✗    |   ✗   |
| Archive Task    |   ✓   |   ✓   |   ✗    |   ✗    |   ✗   |
| Start Voting    |   ✓   |   ✓   |   ✓    |   ✗    |   ✗   |
| Vote            |   ✓   |   ✓   |   ✓    |   ✗    |   ✓   |
| Reveal Votes    |   ✓   |   ✓   |   ✓    |   ✗    |   ✗   |
| Reset Votes     |   ✓   |   ✓   |   ✓    |   ✗    |   ✗   |
| Invite Members  |   ✓   |   ✓   |   ✗    |   ✗    |   ✗   |
| Update Settings |   ✓   |   ✓   |   ✗    |   ✗    |   ✗   |
| Create Labels   |   ✓   |   ✓   |   ✓    |   ✗    |   ✗   |
| Promote Guest   |   ✓   |   ✓   |   ✗    |   ✗    |   ✗   |

---
