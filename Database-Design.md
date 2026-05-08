# Database Design

The application uses a relational database to store user accounts, activities, exercise plans, race information, community feed interactions, and friendships. The project originally used SQLite during early development, but the final version uses PostgreSQL through Neon so the team can work with a shared database.

<img width="900" alt="Database Diagram" src="https://github.com/user-attachments/assets/6e6de31d-523e-4abb-84f5-47d6f8c151be" />

---

## Main Entities

### 1. Users (`users`)

**Description:**  
The `users` table stores registered user accounts.

**Primary Key:**  
`id`

**Key Fields:**
- `name`
- `email` — unique login identifier
- `password` — stored as a hashed password

**Relationships:**
- One-to-many with `activities`
- One-to-many with `plans`
- One-to-many with `races`
- One-to-many with `activity_likes`
- One-to-many with `activity_comments`
- One-to-many with `friendships`

---

### 2. Activities (`activities`)

**Description:**  
The `activities` table stores workouts logged by users. It supports normal activity tracking, dashboard statistics, GPX route data, public/private visibility, and optional plan linking.

**Primary Key:**  
`id`

**Foreign Keys:**
- `user_id` references `users.id`
- `plan_id` references `plans.id`

**Key Fields:**
- `type`
- `date`
- `duration`
- `distance`
- `notes`
- `route_data`
- `is_public`
- `plan_id`

**Relationships:**
- Belongs to one user
- Can be linked to one exercise plan
- Can have many likes
- Can have many comments
- Can appear in the Community Feed if `is_public` is enabled

---

### 3. Plans (`plans`)

**Description:**  
The `plans` table stores structured exercise plans created by users. This replaced the earlier idea of simple planned workouts and supports more detailed training goals.

**Primary Key:**  
`id`

**Foreign Key:**  
`user_id` references `users.id`

**Key Fields:**
- `name`
- `exercise_type`
- `frequency`
- `target_duration`
- `target_distance`
- `notes`
- `created_at`
- `status`

**Relationships:**
- Belongs to one user
- Can be linked to many activities
- Can have many plan adherence records

---

### 4. Plan Adherence (`plan_adherence`)

**Description:**  
The `plan_adherence` table records how well a user follows a training plan. It allows users to track plan sessions, ratings, and notes.

**Primary Key:**  
`id`

**Foreign Keys:**
- `user_id` references `users.id`
- `plan_id` references `plans.id`

**Key Fields:**
- `session_date`
- `rating`
- `notes`
- `created_at`

**Relationships:**
- Belongs to one user
- Belongs to one plan

---

### 5. Races (`races`)

**Description:**  
The `races` table stores race tracker information, including upcoming races, completed races, finish times, and personal best status.

**Primary Key:**  
`id`

**Foreign Key:**  
`user_id` references `users.id`

**Key Fields:**
- `name`
- `race_type`
- `location`
- `date`
- `finish_time`
- `is_pb`
- `status`

**Relationships:**
- Belongs to one user

---

### 6. Activity Likes (`activity_likes`)

**Description:**  
The `activity_likes` table stores likes on public activities in the Community Feed.

**Primary Key:**  
`id`

**Foreign Keys:**
- `activity_id` references `activities.id`
- `user_id` references `users.id`

**Key Fields:**
- `created_at`

**Relationships:**
- Belongs to one activity
- Belongs to one user

The unique index on `activity_id` and `user_id` prevents a user from liking the same activity more than once.

---

### 7. Activity Comments (`activity_comments`)

**Description:**  
The `activity_comments` table stores comments on public activities in the Community Feed.

**Primary Key:**  
`id`

**Foreign Keys:**
- `activity_id` references `activities.id`
- `user_id` references `users.id`

**Key Fields:**
- `body`
- `created_at`

**Relationships:**
- Belongs to one activity
- Belongs to one user

---

### 8. Friendships (`friendships`)

**Description:**  
The `friendships` table stores connections between users. This supports friend search and friends-only feed filtering.

**Primary Key:**  
`id`

**Foreign Keys:**
- `from_user_id` references `users.id`
- `to_user_id` references `users.id`

**Key Fields:**
- `status`

**Relationships:**
- Connects one user to another user

The unique index on `from_user_id` and `to_user_id` prevents duplicate friendship records between the same users.

---

## Relationship Summary

- One user can have many activities.
- One user can create many exercise plans.
- One user can record many races.
- One user can like and comment on many public activities.
- One user can have many friendship records.
- One plan can be linked to many activities.
- One plan can have many adherence records.
- One activity can have many likes and comments.
- Public activities appear in the Community Feed, while private activities remain hidden.

---

## Design Notes

The database was designed around the `users` table because most records belong to a specific user. This makes it easier to store and retrieve personalised data such as activities, plans, races, likes, comments, and friendships.

The `is_public` field in the `activities` table is important because it controls whether an activity appears in the Community Feed. This allows users to share selected activities while keeping private workouts hidden.

The database also separates likes, comments, friendships, and plan adherence into their own tables. This keeps the structure cleaner and makes the system easier to extend in the future.