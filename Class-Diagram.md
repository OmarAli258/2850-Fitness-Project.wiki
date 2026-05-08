## Class Diagram

The class diagram below shows the main parts of the final FitTrack system and how they connect to each other.

Although the project is built using Flask routes, templates, functions, and PostgreSQL tables rather than formal Python classes, this diagram helps show the main data objects in the system and what each one is responsible for.

<img width="900" alt="FitTrack Class Diagram" src="https://github.com/user-attachments/assets/2d8ff115-d331-4ad7-b870-a36690ed230f" />

---

## Main Classes

### User

The `User` class represents someone who has registered for FitTrack. Each user has an ID, name, email, and hashed password.

The user is the main part of the system because activities, exercise plans, races, and friendships all belong to a specific user.

### Activity

The `Activity` class represents a workout that a user logs. This can include the activity type, date, duration, distance, notes, visibility, GPX route data, and an optional link to a plan.

Activities are connected to users through `user_id`, so each user can only access their own activity records. Activities can also be linked to an exercise plan through `plan_id`.

The `visibility` field controls whether the activity is private or public. Public activities can appear in the Community Feed, while private activities stay hidden.

### ExercisePlan

The `ExercisePlan` class represents a structured training plan created by a user. It includes details such as the plan name, exercise type, frequency, session time, target distance, notes, and status.

This was added because the final system supports users who want to plan their training, not just record completed workouts. One exercise plan can be linked to several activities.

### Race

The `Race` class represents races that a user wants to track. It includes the sport, location, date, race length, finish time, personal best status, and ranking.

Races are linked to users through `user_id`. The system can separate upcoming races from past races and also record results for completed races.

### CommunityFeed

The `CommunityFeed` class represents the social feed feature. The feed does not need to store separate posts because it mainly displays activities that users have marked as public.

This allows users to see public activities from everyone or filter the feed to show activities from friends only.

### Friendship

The `Friendship` class represents connections between users. It links one user to another user using `user_id` and `friend_id`.

This supports the friend search feature and allows the Community Feed to show friends-only activity posts.

### Database

The `Database` class represents the PostgreSQL database layer. It is included to show that the system stores and retrieves data through the backend database functions.

It is shown as a supporting layer rather than a normal data object. This is because the actual app uses database functions such as `get_connection()` and `setup_database()` rather than a formal database class.

---

## Relationships

- A `User` can have many `Activity` records.
- A `User` can create many `ExercisePlan` records.
- A `User` can record many `Race` records.
- A `User` can have many `Friendship` records.
- Each `Activity`, `ExercisePlan`, `Race`, and `Friendship` belongs to a specific user through `user_id`.
- An `ExercisePlan` can be linked to many `Activity` records.
- The `CommunityFeed` displays activities that are marked as public.
- `Friendship` connects users together and allows the feed to show friends-only activities.

---

## Design Update After Development

This class diagram was updated after development so that it matches the final version of FitTrack. The earlier design focused mainly on users, activities, statistics, and races. As the project developed, more features were added, including exercise plans, public/private activity visibility, GPX route support, community feed filtering, friendships, race ranking, and personal best tracking.

Overall, the updated diagram shows how FitTrack developed from a basic activity tracker into a more complete fitness platform with planning, social sharing, route support, and race tracking.