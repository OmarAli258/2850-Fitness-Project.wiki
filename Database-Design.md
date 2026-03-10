# Database Design

The application uses a relational database to store user and activity data. The database structure is designed to support user accounts, activity tracking, planned workouts, and race information.

![alt](https://github.com/OmarAli258/2850-Fitness-Project/blob/main/Wiki_resources/Database_diagram.png)

---

## Main Entities

### 1. Users (`users`)
* **Description:** The core table for the application
* **Primary Key:** `user_id`
* **Key Fields:** `full_name`, `email` (Unique), `password`, `user_type`
* **Relationships:** * One-to-many with `activities`
    * One-to-many with `planned_workouts`
    * One-to-many with `races`

### 2. Activities (`activities`)
* **Description:** Logs individual, completed workouts or tracked events, including the specific metrics for that session.
* **Primary Key:** `activity_id`
* **Foreign Key:** `user_id` (References `users.user_id`)
* **Key Fields:** `activity_type`, `date`, `duration`, `distance`
* **Relationships:** Belongs to a specific user.

### 3. Planned Workouts (`planned_workouts`)
* **Description:** Tracks future workouts scheduled by the user and monitors their current completion status.
* **Primary Key:** `plan_id`
* **Foreign Key:** `user_id` (References `users.user_id`)
* **Key Fields:** `date`, `status`
* **Relationships:** Belongs to a specific user.

### 4. Races (`races`)
* **Description:** Contains metadata about specific race events a user has entered, alongside their performance goals.
* **Primary Key:** `race_id`
* **Foreign Key:** `user_id` (References `users.user_id`)
* **Key Fields:** `race_name`, `target_time`
* **Relationships:** Belongs to a specific user.