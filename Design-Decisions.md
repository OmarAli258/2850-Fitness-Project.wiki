# Design Decisions

This page documents the key design decisions made during the planning and development of the FitTrack fitness training web application.

---

## Inspiration from Existing Fitness Applications

The design of the system was influenced by existing fitness applications such as MyFitnessPal and Strava. These platforms provide clear interfaces for tracking workouts, reviewing progress, and encouraging users to stay consistent.

Key ideas inspired by these applications include:

- A dashboard that provides a quick overview of activity and progress
- Simple navigation between major sections of the application
- Clear presentation of exercise data and statistics
- Activity history that users can review over time
- Social and community-style features for motivation

These references helped guide the overall layout, navigation, and user experience of the application.

---

## Consistent Dark/Yellow Visual Style

A dark background with yellow accents was chosen to create a strong and recognisable visual identity for FitTrack. The dark theme gives the application a modern fitness-focused appearance, while the yellow accent colour is used to highlight important buttons, actions, and statistics.

This design decision helps:

- Improve visual consistency across pages
- Make key actions easier to identify
- Create a more polished and energetic fitness theme
- Support readability through high contrast

Cards, rounded corners, icons, and consistent spacing were also used to make the interface easier to scan and more visually organised.

---

## Dashboard as the Main Page After Login

The dashboard was designed as the main page after login because it gives users a quick summary of their fitness progress.

It displays important information such as:

- Total workouts
- Total time
- Total distance
- Favourite activity
- Race totals
- Recent activities
- Dashboard charts

This supports the project requirement of allowing users to monitor their training and review progress over time. It also helps returning users access key information without needing to search through multiple pages.

---

## Separate Logged-In and Logged-Out Home States

The home page was designed with two different states:

- A logged-out version for new or unauthenticated users
- A logged-in version for returning users

The logged-out version focuses on introducing FitTrack and guiding users towards **Sign Up** or **Login**. The logged-in version provides quicker access to the dashboard and logout option.

This improves usability because users are shown actions that are relevant to their current state.

---

## Support for Multiple Exercise Types

The system allows users to record different types of physical activities, including running, cycling, swimming, gym workouts, walking, yoga, hiking, rowing, football, and other activities.

This decision was made to align with the project requirement that the system should support multiple exercise types. It also supports different user groups, from casual users trying new activities to competitive users tracking structured training.

---

## Dedicated Activity Logging Page

Activity logging is handled on a dedicated page where users can record details about their workouts, including:

- Activity type
- Date
- Duration
- Distance in km
- Notes
- Optional GPX file upload
- Optional plan linking
- Public/private visibility

Separating this feature from the dashboard keeps the dashboard focused on summaries while allowing the activity form to collect more detailed information.

This supports the requirement of allowing users to record and track exercise activities clearly.

---

## Activity History, Search and Filtering

An activities page allows users to view, search, filter, edit, and delete activity records.

This supports the requirement that users should be able to review and search historical exercise data. The page also separates activities into upcoming and past sections, making it easier for users to understand what has already been completed and what is still planned.

This design decision improves usability by helping users manage their training records more efficiently.

---

## Exercise Plans for Structured Training

Exercise plans were added to support users who want more structure in their fitness routine. Plans allow users to set goals such as exercise type, frequency, target duration, target distance, and status.

This feature supports:

- Beginners who need guidance and structure
- Intermediate users who want to improve consistency
- Competitive users who need organised training plans

This decision links directly to the project requirement that the system should allow users to plan a programme of exercise.

---

## Community Feed and Public Activity Sharing

A community feed was added to support motivation and social engagement. Users can choose to make selected activities public, allowing them to appear in the feed.

This decision was made because some personas benefit from seeing what other users are doing, sharing progress, and feeling part of a wider fitness community.

To balance motivation with privacy, activities are not forced to be public. Users can control whether an activity is shared.

---

## GPX Upload Support

GPX upload support was added for route-based activities such as running, cycling, and hiking. This allows users to attach route data to an activity.

This design decision supports more advanced users and competitive athletes who may want to record route-based training information. It also extends the activity logging system beyond basic text input.

---

## Race Tracking

The system allows users to record upcoming races, completed races, finish times, and personal best status.

Race tracking supports users training for competitions and directly aligns with the project brief, which mentions users preparing for events such as races or triathlons.

The Race Tracker page separates upcoming and past races so that users can prepare for future events while still reviewing completed results.

---

## PostgreSQL Database for Shared Development

The project originally used SQLite during early development because it was simple and useful for local testing. Later, the system moved to PostgreSQL using a shared database connection.

This decision was made because PostgreSQL is better suited for team development and deployment. It allows the application to connect to a shared database rather than relying on each developer’s local `.db` file.

The database connection is stored in a `.env` file using `DATABASE_URL`, keeping sensitive information separate from the main codebase.

---

## Password Hashing for User Security

Password hashing was added to avoid storing plain-text passwords in the database. The system uses Werkzeug security functions to hash passwords during registration and check passwords during login.

This improves security because even if the database is viewed, the original password is not directly visible.

This design decision supports safer user authentication and better handling of personal account data.

---

## Incremental Feature Development

The project began with the core functionality described in the specification:

- User registration and login
- Recording exercise activities
- Viewing activity history
- Displaying statistics
- Tracking races

As development progressed, additional features were added, including:

- Exercise plans
- Community feed
- GPX upload support
- Public/private activity visibility
- PostgreSQL database integration
- Improved dashboard statistics
- Wireframes V2 reflecting the updated system

This incremental approach allowed the team to build the basic system first, then extend it with more advanced features once the main functionality was working.