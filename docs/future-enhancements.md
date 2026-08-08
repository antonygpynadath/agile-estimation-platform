# 15. Future Enhancements

The following features are intentionally excluded from the initial version but can be added without major schema changes.

## Teams / Organisations

Support multiple organisations with isolated projects and users.

```
Organisation

↓

Project

↓

Room
```

---

## Multiple Vote Sessions

Support estimation history by allowing multiple vote sessions per task.

```
Task

↓

VoteSession

↓

Vote
```

The current schema already supports this with minimal changes.

---

## Audit Logs

Record important actions such as:

- Project updates
- Role changes
- Task edits
- Vote reveals

---

## Notifications

Support:

- Email notifications
- In-app notifications
- Push notifications

---

## Jira Integration

Synchronise tasks with external issue trackers.

Potential fields:

```
external_id

external_provider

sync_status
```

---

## Analytics

Track estimation metrics such as:

- Average estimation time
- Vote distribution
- Estimation accuracy
- Team participation

---

## AI-Assisted Estimation

Future support for AI-generated effort suggestions.

Potential additions:

- Suggested estimate
- Confidence score
- Explanation
- Historical comparisons

---

## Public API

Expose a REST or GraphQL API for integrations.

---
