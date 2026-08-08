# 4. Business Rules

The following rules define the behaviour of the system.

These rules are considered mandatory implementation requirements.

## Users

- A user may authenticate using Email, Google, or both.
- A user account is uniquely identified by email.
- Guest users have no authentication provider.
- Registered users must have at least one authentication provider.
- When a guest is created the server returns the guest User UUID to the client.
- The client persists the guest User UUID in `localStorage` under the key `guest_user_id` to re-identify the same guest on refresh.
- A guest may convert to a registered account by supplying the guest User UUID to the conversion API along with registration credentials.
- Conversion updates the existing User record in place; the UUID does not change.
- All memberships, votes, and role assignments are retained after conversion.

---

## Projects

- Only authenticated users may create projects.
- Only authenticated users may join projects.
- A project contains multiple rooms.
- Projects cannot contain other projects.

---

## Rooms

- Rooms may exist without projects.
- Rooms belong to at most one project.
- Rooms cannot change projects after creation.
- Rooms may contain authenticated users and guests simultaneously.

---

## Membership

- Project members inherit room membership.
- Room roles may override inherited project roles.
- Removing a project member removes inherited room access.
- Room-specific members may exist even if they are not project members.

---

## Voting

- Each task owns exactly one voting session.
- Each participant may submit only one vote.
- Votes remain hidden until revealed.
- Clearing votes removes every vote in the session.
- Clearing votes does not create vote history.

---

## Share Links

- Share links are password protected.
- Multiple guests may join using the same link.
- Every guest receives an independent identity.
- Guest identities are independent of one another.

---

## Labels

- Labels may belong to projects.
- Labels may belong to rooms.
- A room may use both project labels and room labels simultaneously.

---

## Soft Deletes

Business entities should never be physically deleted.

Deletion marks records as inactive.

Default application queries should ignore soft-deleted records.

---
