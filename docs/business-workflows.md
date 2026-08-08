# 12. Business Workflows

---

# 12.1 User Registration

```
User Registers

↓

Validate Email

↓

Create User

↓

Create UserAuth

↓

Authenticated
```

---

# 12.2 Google Sign-In

```
Google

↓

Verify Token

↓

Find User

↓

Exists?

↓

YES

↓

Attach Google Provider (if required)

↓

Authenticated
```

Otherwise

```
Create User

↓

Create UserAuth

↓

Authenticated
```

---

# 12.3 Guest Join

```
Guest Opens Share Link

↓

Validate Password

↓

Choose Display Name

↓

Create Guest User

↓

Return Guest User UUID

↓

Client Stores UUID in localStorage (guest_user_id)

↓

Create RoomMember

↓

Viewer Role
```

On refresh the client reads `guest_user_id` from `localStorage` and sends the UUID so the server can re-identify the same guest without prompting for a display name again.

---

# 12.4 Project Creation

```
Authenticated User

↓

Create Project

↓

Create ProjectMember

Role = OWNER
```

---

# 12.5 Room Creation

```
Authenticated User

↓

Create Room

↓

Create RoomSettings

↓

Create RoomMember

Role = OWNER

↓

(Optional)

Attach Project
```

---

# 12.6 Member Invitation

### Email Invitation

```
Invite

↓

Invitation Created

↓

Email Sent

↓

Accept

↓

Membership Created
```

---

### Share Link

```
Share Link

↓

Password

↓

Guest User

↓

Room Membership
```

---

# 12.7 Task Lifecycle

```
Pending

↓

Voting

↓

Completed

↓

Archived
```

Only one task per room may enter the Voting state.

---

# 12.8 Voting Lifecycle

```
Task Selected

↓

Vote Session Started

↓

Members Vote

↓

Votes Hidden

↓

Reveal

↓

Results Visible

↓

Complete

OR

↓

Reset

↓

Vote Again
```

Resetting votes removes every Vote record associated with the current VoteSession.

The VoteSession itself remains.

---

# 12.9 Role Override Workflow

```
Project

Alice

Admin

↓

Room

Alice

Admin

↓

Owner changes role

↓

Member

↓

Project remains

Admin
```

Room overrides never modify Project membership.

---

# 12.10 Guest Promotion

```
Guest

↓

Viewer

↓

Owner

↓

Promote

↓

Member
```

This change affects only the Room.

Guests never become Project Members.

---

# 12.11 Guest Conversion

```
Client Reads guest_user_id from localStorage

↓

Call Conversion API (UUID + Registration Credentials)

↓

Server Looks Up User by UUID

↓

Verify is_guest = true

↓

Update User (is_guest = false, set email)

↓

Create UserAuth Record

↓

Return Authenticated Session

↓

Client Removes guest_user_id from localStorage
```

All room memberships, votes, and role assignments made during the guest session are preserved.

The underlying User UUID does not change during conversion.

---
