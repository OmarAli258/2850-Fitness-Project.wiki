## Class Diagram

The class diagram below shows the main data entities used in the FitTrack system and how they relate to each other.

Although the application is implemented using Flask routes, functions, templates, and SQLite tables rather than formal Python classes, the diagram represents the main system entities and their responsibilities.

<img width="846" height="988" alt="image" src="https://github.com/user-attachments/assets/ecae3dbf-9972-495d-af07-463d6355cf1b" />

### Main Classes

#### User
The `User` class represents a registered user of the system. Each user has a unique ID, name, email, and hashed password. Users can register, log in, and be found by their user ID.

#### Activity
The `Activity` class represents a physical activity logged by a user. This includes details such as the activity type, date, duration, distance, and notes. Activities are linked to users through `user_id`, meaning each activity belongs to a specific user.

#### Race
The `Race` class represents race tracker information, such as race name, race type, location, date, finish time, personal best status, and race status. Each race is also linked to a user through `user_id`.

#### Database
The `Database` class represents the SQLite database layer used by the system. It handles the database connection and table setup through `get_connection()` and `setup_database()`.

### Relationships

- A `User` can have many `Activity` records.
- A `User` can have many `Race` records.
- Each `Activity` and `Race` belongs to one specific `User` through the `user_id` field.

This structure allows the system to store user-specific fitness data and ensure that each user only accesses their own activities and race records.