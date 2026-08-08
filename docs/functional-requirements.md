# 3. Functional Requirements

## 3.1 Authentication

The application shall support:

- Email & Password authentication
- Google Authentication

Both methods must be capable of authenticating the same user account.

Example

John registers using Email.

Later John signs in with Google using the same email.

The application must recognise this as the same user instead of creating a second account.

---

## 3.2 Guest Users

Users may enter a room without creating an account.

Guest users:

- join using a password-protected room link
- choose a temporary display name
- receive Viewer permission
- may vote
- may have their role promoted by an Owner or Admin
- cannot access projects
- do not possess authentication credentials

Guest users are represented as lightweight User records.

They do not have authentication providers.

### Guest Persistence Across Refreshes

When a guest is created the server returns the guest `User` UUID.

The client stores this UUID in `localStorage` under the key `guest_user_id`.

On subsequent page loads the client sends this UUID so the server can re-identify the same guest without requiring the display name to be entered again.

### Guest Conversion

A guest may register at any time without losing their room participation data.

The conversion API accepts the `guest_user_id` UUID and the desired registration credentials.

The server promotes the guest record to a registered user and creates the appropriate `UserAuth` entry.

All existing memberships, votes, and role assignments are preserved because the `User` UUID remains unchanged.

After a successful conversion the client removes `guest_user_id` from `localStorage`.

---

## 3.3 Projects

Authenticated users may create Projects.

Projects are logical containers used to organise multiple estimation rooms.

Projects are optional.

Rooms may exist independently.

A project cannot contain another project.

---

## 3.4 Rooms

Rooms represent estimation sessions.

A room may:

- exist independently
- belong to one project
- contain multiple tasks
- contain members
- contain guest participants
- contain labels
- define voting behaviour

A room may never be moved to another project after creation.

---

## 3.5 Tasks

A task belongs to one room.

Each task contains:

- Title
- Description (optional)
- Labels (optional)
- Story Link (optional)
- Assignee (optional)
- Status

Each task owns exactly one voting session.

---

## 3.6 Voting

Users estimate a task using Planning Poker.

Requirements:

- hidden votes
- reveal mechanism
- one vote per participant
- clear votes
- vote again
- no historical vote storage

Only the current voting state is retained.

---

## 3.7 Voting Presets

Voting values are configurable.

A room may use:

- Fibonacci
- T-Shirt
- Sequential
- Custom

Custom presets belong only to that room.

Global presets are reusable across every room.

---

## 3.8 Labels

Labels exist in two scopes.

### Project Labels

Available in every room belonging to the project.

Examples

- Backend
- API
- Sprint-5

---

### Room Labels

Visible only inside that room.

Examples

- Spike
- Discussion
- Needs Review

---

## 3.9 Invitations

Users may invite participants using:

- Email invitation
- Password-protected room links

Projects only support authenticated users.

Rooms support both authenticated and guest users.

---

## 3.10 Roles

Roles are scoped.

Projects maintain project roles.

Rooms maintain room roles.

Room roles inherit from project roles by default.

A room role may override the inherited role.

Changing a room role must never modify the project role.

---
