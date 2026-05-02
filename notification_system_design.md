# Notification System Design

## Overview

This is the design document for the campus notifications microservice.  
The system fetches notifications from the test server and surfaces the top N most important unread ones based on a priority ranking.

---

## Priority Algorithm

Notifications are ranked using two factors:

1. **Placement score** — how important the notification type is
2. **Recency** — more recent notifications rank higher when scores are equal

### Type weights

| Type       | Weight |
|------------|--------|
| Result     | 10     |
| Placement  | 9      |
| Event      | 7      |
| News       | 5      |
| General    | 3      |

### Sort logic

```
priority = typeWeight * 1000 + recencyScore
```

`recencyScore` is computed from the timestamp — newer = higher score.

---

## Folder Structure

```
notification_app_be/
  src/
    controllers/    <- request handlers
    services/       <- business logic (priority sort etc)
    routes/         <- express route definitions
    middleware/     <- auth, logging injection
    repo/           <- data fetching from test server
    utils/          <- helpers
    config/         <- env config
```

---

## API Endpoints (Backend)

| Method | Route | Description |
|--------|-------|-------------|
| GET | /notifications | fetch + return top N priority notifications |

Query params supported: `limit`, `page`, `notification_type`

---

## Notes

- No DB needed — notifications are fetched live from the test server
- Auth token must be included in every request to the test server
- Logging middleware is called at each significant step
