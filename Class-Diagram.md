## Class Diagram

The class diagram below shows the main data entities used in the final FitTrack system and how they relate to each other.

Although the application is implemented using Flask routes, functions, templates, and PostgreSQL database tables rather than formal Python classes, the diagram represents the main system entities, their attributes, methods, and responsibilities at a design level.

<img width="900" alt="FitTrack Class Diagram" src="https://github.com/user-attachments/assets/2d8ff115-d331-4ad7-b870-a36690ed230f" />

---

## Main Classes

### User

The `User` class represents a registered user of the system. Each user has a unique ID, name, email, and hashed password. Users can register, log in, log out, and be found by their user ID.

This class is central to the system because activities, exercise plans, races, and friendships are all linked back to a specific user.

### Activity

The `Activity` class represents a workout logged by a user. This includes details such as activity type, date, duration, distance, notes, visibility, GPX route data, and an optional plan ID.

Activities are linked to users through `user_id`, meaning each activity belongs to a specific user. Activities can also be linked to an exercise plan through `plan_id`.

The `visibility` attribute controls whether an activity is private or public. Public activities can appear in the Community Feed, while private activities remain hidden.

### ExercisePlan

The `ExercisePlan` class represents a structured training plan created by a user. It includes details such as plan name, exercise type, frequency, session time, target distance, notes, and status.

This class was added after development progressed because the final system supports structured training rather than only individual activity logging. One exercise plan can be linked to multiple activities.

### Race

The `Race` class represents race tracker information. It includes details such as sport, location, date, race length, finish time, personal best status, and ranking.

Each race is linked to a user through `user_id`. The system separates upcoming races from past races and can calculate personal bests and rankings based on race results.

### CommunityFeed

The `CommunityFeed` class represents the feed feature. It does not necessarily store separate feed posts; instead, it displays activities that have been marked as public.

The feed can show public activities from everyone or filter activities based on friends. This supports the social and motivational side of the application.

### Friendship

The `Friendship` class represents connections between users. It stores the relationship between a user and another user through `user_id` and `friend_id`.

This supports the friend search and friends-only filtering shown in the Community Feed.

### Database

The `Database` class represents the PostgreSQL database layer used by the system. It handles the database connection and table setup through functions such as `get_connection()` and `setup_database()`.

The database is shown as a supporting layer rather than a direct entity relationship. The main class relationships show how the application data is linked, while the database layer represents where this data is stored and retrieved through the backend data files.

---

## Relationships

- A `User` can have many `Activity` records.
- A `User` can create many `ExercisePlan` records.
- A `User` can have many `Race` records.
- A `User` can have many `Friendship` records.
- Each `Activity`, `ExercisePlan`, `Race`, and `Friendship` belongs to a specific user through `user_id`.
- An `ExercisePlan` can be linked to many `Activity` records.
- The `CommunityFeed` displays `Activity` records where visibility is set to public.
- `Friendship` connects users together and allows the feed to filter between friends-only activities and everyone’s public activities.

---

## Design Update After Development

The class diagram was updated after development to reflect the final FitTrack system. The original design focused mainly on users, activities, statistics, and races. The final version also includes exercise plans, public/private activity visibility, GPX route support, community feed filtering, friend relationships, race ranking, and personal best tracking.

This updated structure better reflects the final application because FitTrack developed from a basic activity tracker into a broader fitness platform with planning, social sharing, route support, and race tracking features.