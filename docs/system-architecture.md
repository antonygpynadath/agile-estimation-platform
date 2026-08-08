# 5. High-Level System Architecture

The platform is organised around six primary domains.

```

                User
                  │
        ┌─────────┴─────────┐
        │                   │
   Authentication      Membership
        │                   │
        └─────────┬─────────┘
                  │
              Project
                  │
              contains
                  │
                Room
                  │
      ┌───────────┼────────────┐
      │           │            │
    Tasks      Members      Labels
      │
 Voting Session
      │
     Votes

```

Each domain is isolated.

Relationships are maintained using foreign keys.

Business logic should be enforced primarily by the backend service layer while database constraints guarantee data integrity.

---
