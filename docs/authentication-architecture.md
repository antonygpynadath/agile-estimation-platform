# 6. Authentication Architecture

Authentication is intentionally separated from user identity.

The database distinguishes between:

- **Who the participant is** (User)
- **How the participant logs in** (UserAuth)

This separation enables:

- Email login
- Google login
- Guest participation
- Future authentication providers

without changing the core User model.

## 6.1 User

The User entity represents every participant in the system.

A User may be:

- Registered
- Guest

The User entity stores profile information only.

It does **not** store authentication credentials.

Typical attributes include:

- Name
- Email (nullable for guests)
- Avatar
- Guest flag
- Audit timestamps
- Soft delete metadata

## 6.2 UserAuth

Authentication methods are stored separately.

Each record links one User to one authentication provider.

Initially supported providers are:

- EMAIL
- GOOGLE

A registered user may have:

- EMAIL only
- GOOGLE only
- EMAIL + GOOGLE

Guest users have no UserAuth record.

## 6.3 Authentication Flows

### Email Registration

1. Validate that the email is not already in use.
2. Create the `User` record.
3. Hash the password using Argon2id (preferred) or bcrypt.
4. Create a `UserAuth` record with provider `EMAIL`.
5. Return an authenticated session.

### Email Login

1. Locate the `UserAuth` record for provider `EMAIL`.
2. Verify the supplied password against the stored hash.
3. Return the associated `User`.

### Google Sign-In (Existing User)

1. Verify the Google ID token.
2. Extract the verified email address and Google subject identifier.
3. Search for a `User` with the same email.
4. If the user exists and does not already have a `GOOGLE` authentication record, create one.
5. Return the existing user account.

This ensures a single identity regardless of login method.

### Google Sign-In (New User)

1. Verify the Google ID token.
2. Extract the verified email address.
3. If no matching user exists:
   - Create a `User`.
   - Create a `UserAuth` record with provider `GOOGLE`.
4. Return an authenticated session.

### Guest Access

1. User opens a password-protected room link.
2. Password is validated.
3. User enters a display name.
4. A lightweight `User` record is created with:
   - `is_guest = true`
   - `email = NULL`
5. No `UserAuth` record is created.
6. The user is added to the room as a `Viewer`.
7. The server returns the guest `User` UUID in the response.
8. The client stores the UUID in `localStorage` under the key `guest_user_id`.

On subsequent page loads, the client reads `guest_user_id` from `localStorage` and sends it with requests so the server can re-identify the same guest without prompting for a display name again.

Guests are treated as first-class participants for voting and permissions but cannot authenticate or access projects.

### Guest Conversion

A guest may convert to a registered account at any time.

1. The client reads `guest_user_id` from `localStorage`.
2. The client calls the conversion API, supplying:
   - The `guest_user_id` UUID.
   - The desired registration credentials (email + password or Google token).
3. The server locates the `User` record by the supplied UUID and confirms `is_guest = true`.
4. The server updates the record:
   - Sets `is_guest = false`.
   - Sets `email` to the supplied address.
5. The server creates a `UserAuth` record for the chosen provider.
6. The server returns an authenticated session for the now-registered user.
7. The client removes `guest_user_id` from `localStorage`.

All room memberships, votes, and role assignments made during the guest session are preserved on the converted account because the underlying `User` UUID does not change.

---

**End of Part 1**

---
