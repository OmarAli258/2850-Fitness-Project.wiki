# Design Decisions

This page documents key design decisions made during the planning stage of the fitness training web application.

---

## Inspiration from Existing Fitness Applications

The design of the system was influenced by existing fitness applications such as MyFitnessPal and Strava. These platforms provide intuitive interfaces for tracking workouts and analysing fitness progress.

Key ideas inspired by these applications include:

- A dashboard that provides a quick overview of activity and progress
- Simple navigation between major sections of the application
- Clear presentation of exercise data and statistics

These references helped guide the overall layout and user experience of the application.

---

## Dashboard as the Main Page

The dashboard was designed as the main page after login to provide users with a quick overview of their exercise activity.

It displays important information such as:

- Weekly activity summary
- Planned workouts
- Upcoming race information
- Recent activities

This supports the project requirement of allowing users to monitor their training and review their progress.

---

## Support for Multiple Exercise Types

The system allows users to record different types of physical activities such as running, cycling, and gym workouts.

This decision was made to align with the project requirement that the system should support multiple exercise types.

---

## Dedicated Activity Logging Page

Activity logging is handled on a dedicated page where users can record details about their workouts, including activity type, duration, and distance.

Separating this feature from the dashboard keeps the interface simple while allowing users to record detailed activity information.

This supports the requirement of allowing users to record and track their exercise activities.

---

## Activity History and Search

An activities page allows users to view and search their past workout records.

This supports the requirement that users should be able to review and search historical exercise data.

---

## Separate Statistics Page

Statistics are displayed on a separate page where users can view summaries and visualisations of their training data.

This supports the requirement of providing summary statistics and insights into a user's historical exercise activity.

---

## Race Tracking

The system allows users to record races and race results, which are displayed on the dashboard.

This supports the requirement that users training for events should be able to track competitions and personal performance.

---

## Minimal Initial Feature Set

The system focuses first on implementing the core functionality described in the project specification:

- Recording exercise activities
- Viewing activity history
- Displaying statistics
- Tracking races

Additional features may be considered later once the basic system is fully implemented.
