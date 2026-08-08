# 13. Business Constraints

The backend must enforce the following rules.

## Authentication

- Email addresses must be unique for registered users.
- Guest users cannot authenticate.
- A registered user must have at least one authentication provider.

---

## Projects

- Every project must have exactly one Owner.
- Owners cannot leave without transferring ownership.
- Guests cannot become Project Members.

---

## Rooms

- Every room must have exactly one Owner.
- Rooms cannot change projects after creation.
- RoomSettings must always exist.

---

## Tasks

- Every task belongs to one room.
- Every task has one VoteSession.
- Only one task per room may be in the Voting state.
- `room.active_task_id` must always reference the task currently in the Voting state or be `NULL`.

---

## Voting

- One vote per user per VoteSession.
- Votes remain hidden until revealed.
- Resetting a vote session removes all associated Vote records.
- Vote history is not retained.

---

## Labels

- Labels belong to either a Project or a Room.
- Task labels must reference labels accessible within that task's room.

---

## Invitations

- Invitations reference either a Project or a Room.
- Invitations never expire automatically.
- Accepted invitations cannot be accepted again.

---

## Share Links

- Passwords must be hashed.
- Multiple guests may use the same share link.
- Disabling a share link prevents new joins only.

---
