# 16. Conclusion

This document defines the database architecture for the Agile Estimation Tool.

The design prioritises:

- Clear separation of concerns
- Third Normal Form (3NF)
- UUID-based identifiers
- Role-based access control
- Extensibility
- Soft deletes
- PostgreSQL best practices

The schema supports:

- Email and Google authentication
- Guest access
- Projects and standalone rooms
- Role inheritance with room overrides
- Planning Poker estimation
- Configurable voting presets
- Labels
- Invitations
- Secure share links

The architecture has been designed to accommodate future enhancements with minimal schema changes while remaining simple enough for an initial deployment of fewer than 1,000 users.

---
