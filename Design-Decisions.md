# Design Decisions

This page explains the main design decisions made during the planning and development of the FitTrack fitness training web application.

---

## Inspiration from Existing Fitness Applications

The design of FitTrack was influenced by fitness applications such as MyFitnessPal and Strava. These platforms use clear dashboards, simple navigation, activity histories, and progress summaries to help users stay consistent.

These ideas helped guide the overall layout of FitTrack, especially the dashboard, activity tracking pages, and community-style features.

---

## Dark/Yellow Visual Style

A dark background with yellow accents was chosen to give FitTrack a strong and recognisable fitness theme. The yellow is used to highlight important buttons, statistics, and actions, while the dark background helps create a modern and focused interface.

Cards, rounded corners, icons, and consistent spacing were also used to make pages easier to scan and more visually organised.

---

## Dashboard as the Main Page After Login

The dashboard was designed as the main page after login because it gives users a quick overview of their progress.

It shows key information such as:

- Total workouts
- Total time
- Total distance
- Favourite activity
- Race totals
- Recent activities
- Dashboard charts

This helps users monitor their training without needing to search through multiple pages.

---

## Separate Logged-In and Logged-Out Home Pages

The home page was designed differently depending on whether the user is logged in.

The logged-out version introduces FitTrack and guides users towards **Sign Up** or **Login**. The logged-in version gives returning users quicker access to the **Dashboard** and **Sign Out** option.

This makes the page more useful because users only see actions that are relevant to them.

---

## Support for Multiple Exercise Types

FitTrack supports different exercise types, including running, cycling, swimming, gym workouts, walking, yoga, hiking, rowing, football, and other activities.

This decision was made because the project needed to support a range of users, from casual users trying new activities to more competitive users following structured training.

---

## Dedicated Activity Logging Page

Activity logging is handled on a dedicated page so users can record workout details clearly.

The activity form includes:

- Activity type
- Date
- Duration
- Distance in km
- Notes
- Optional GPX file upload
- Optional plan linking
- Public/private visibility

Keeping this separate from the dashboard allows the dashboard to focus on summaries, while the form can collect more detailed activity information.

---

## Activity History, Search and Filtering

The Activities page allows users to view, search, filter, edit, and delete activity records. Activities are also separated into upcoming and past sections.

This improves usability because users can manage their records more easily and find specific activities without scrolling through everything manually.

---

## Exercise Plans for Structured Training

Exercise plans were added to support users who want more structure in their fitness routine. Users can create plans with exercise type, frequency, target duration, target distance, notes, and status.

This supports beginners who need guidance, intermediate users who want consistency, and competitive users who need organised training plans.

---

## Community Feed and Public Activity Sharing

The Community Feed was added to support motivation and social engagement. Users can choose to make selected activities public so they appear in the feed.

To protect privacy, activities are not public by default. Users can decide whether each activity should remain private or be shared with others.

---

## Friend Search and Feed Filtering

Friend search and feed filtering were added so users can connect with others and choose what they want to see in the feed.

Users can view public activities from everyone or filter the feed to show friends-only activities. This makes the feed more personal and relevant.

---

## GPX Upload Support

GPX upload support was added for route-based activities such as running, cycling, and hiking. This allows users to attach route data to an activity.

This feature supports more advanced users and competitive athletes who may want to record route-based training information.

---

## Race Tracking

The Race Tracker allows users to record upcoming races, completed races, finish times, rankings, and personal bests.

This supports users training for competitions and links directly to the project brief, which mentions users preparing for races or triathlons.

---

## PostgreSQL Database for Shared Development

The project originally used SQLite because it was simple for early local testing. Later, the system moved to PostgreSQL so the team could connect to a shared database.

This was useful for team development because it avoided relying on each person’s local `.db` file. The database connection is stored in a `.env` file using `DATABASE_URL`, keeping sensitive details out of the main codebase.

---

## Password Hashing for User Security

Password hashing was added so that plain-text passwords are not stored in the database. The system uses Werkzeug security functions to hash passwords during registration and check them during login.

This improves account security and shows better handling of user data.

---

## Incremental Feature Development

The project started with the core requirements:

- User registration and login
- Recording exercise activities
- Viewing activity history
- Displaying statistics
- Tracking races

As development progressed, more features were added, including:

- Exercise plans
- Community feed
- Friend search and feed filtering
- GPX upload support
- Public/private activity visibility
- PostgreSQL database integration
- Improved dashboard statistics
- Wireframes V2 reflecting the final system

This incremental approach allowed the team to build the basic system first, then extend it once the main functionality was working.