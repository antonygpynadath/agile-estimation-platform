# 2. Design Goals

The database has been designed with the following priorities.

## 2.1 Simplicity

The application is expected to support fewer than 1,000 users initially.

The schema should therefore prioritize readability and maintainability over premature optimisation.

---

## 2.2 Extensibility

Although the initial feature set is relatively small, the schema should support future additions without requiring significant structural changes.

Examples include:

- Sprint support
- Jira integration
- Azure DevOps integration
- Analytics
- AI-powered estimation
- Team workspaces
- Multiple authentication providers

---

## 2.3 Normalization

The schema should follow Third Normal Form (3NF) wherever practical.

Avoid duplicated business data.

Instead of storing the same information in multiple places, relationships should be expressed using foreign keys.

---

## 2.4 Authentication Separation

User identity and authentication must be treated as separate concepts.

A user represents a person (or guest participant).

Authentication represents one or more login mechanisms associated with that user.

This separation allows:

- Email login
- Google login
- Guest users
- Future authentication providers

without modifying the User table.

---

## 2.5 Soft Deletes

Business data should never be physically deleted.

Every business entity should support soft deletion.

Deleted records should remain available for:

- auditing
- debugging
- accidental recovery

---

## 2.6 UUID Primary Keys

Every primary key should use UUID.

Reasons:

- safer for distributed systems
- easier data migration
- no predictable IDs
- simpler future scaling

---

## 2.7 PostgreSQL First

The schema is designed specifically for PostgreSQL.

The implementation may use:

- UUID
- JSONB (only where appropriate)
- Partial Indexes
- Composite Indexes
- CHECK constraints
- ENUM types
- Foreign Keys

Avoid database-specific features from other vendors.

---
