## Wireframes V2

Full Wireframes V2 folder: [Wireframes V2](https://drive.google.com/drive/folders/1KGAERXNfBvKXyrxXkRaGPt-E1XbBCBwL?usp=sharing)

Wireframes V2 were created after the main development stage to provide a more accurate representation of the current FitTrack interface. Unlike the initial wireframes, these updated designs show not only the page layout, but also the key buttons, form fields, navigation links, feature behaviour, and user interactions across the system.

The updated wireframes reflect the current application features, including authentication, activity logging, dashboard statistics, exercise plans, community feed, friend search, public/private activity visibility, GPX upload support, and race tracking. They also show how the design developed as new features were added and the user experience became more refined.

### Pages Included

- Home Page — Logged Out
- Home Page — Logged In
- Sign Up Page
- Login Page
- Activities Page
- Log Activity Page
- Exercise Plans Page
- Create Plan Page
- Dashboard Page
- Community Feed Page
- Race Tracker Page
- Add Race Page

---

## Design Changes from V1 to V2

- The home page was updated to show separate logged-in and logged-out states, helping new users access Sign Up/Login while returning users can go straight to Dashboard.
- The navigation bar was expanded to include Activities, Plans, Dashboard, Feed, and RaceTracker, making the main features easier to access.
- The logged-out home page now includes clear Sign Up/Login actions, an activity exploration section, and a Log Activity button that directs unauthenticated users towards login-protected features.
- The logged-in home page replaces Sign Up/Login with Dashboard and Sign Out actions, making the page more relevant for authenticated users.
- The Activities page was redesigned with summary cards, search, filtering, Apply/Clear buttons, and separate upcoming/past activity tables.
- The activity form was expanded to include plan linking, GPX upload, notes, and public/private visibility options.
- The Dashboard was improved with real user activity data, dashboard stat cards, chart interactions, recent activities, upcoming activities, and quick access to activity logging.
- Exercise Plans and Create Plan pages were added to support structured training programmes, including frequency, session time, target distance, notes/goals, and active/inactive status.
- The Community Feed was added to support social motivation, friend search, friends list, Friends/Everyone filtering, and public activity sharing.
- The Race Tracker was expanded to separate upcoming and past races, highlight the next race, show ranking, record personal bests, and allow race deletion.
- The Add Race form was updated to include race sport/type, location, date, length, finish time, and automatic personal best calculation.
- The visual design was standardised using a dark background, yellow accents, cards, rounded corners, and icons for consistency and readability.

---

## UX Feedback and Improvements

After reviewing the first version of the interface, we identified that the system needed clearer navigation, more visible user actions, and stronger links between features. Wireframes V2 respond to this by adding clearer call-to-action buttons, labelled form fields, search and filter controls, separate logged-in/logged-out states, and more structured layouts across the main pages.

The updated wireframes also include more detailed annotations to explain how users interact with each page. This includes how activities are searched, filtered, edited, deleted, linked to plans, uploaded with GPX files, shared publicly, or kept private. Race tracking and exercise planning were also made clearer by showing how users create plans, record races, view upcoming/past races, and track personal bests.

---

## Wireframe Screens

### Home Page — Logged Out

<img width="900" alt="Home Page Logged out" src="https://github.com/user-attachments/assets/aeadf79e-91f5-4c90-85df-ae6ef44a0e77" />

This screen introduces FitTrack to new users and provides clear calls to action for Sign Up and Login. The page also includes a motivational quote/banner, a hero fitness image, and an Explore Activities section showing the range of supported activities.

The Log Activity button is visible as a key action, but protected features require authentication, meaning unauthenticated users are directed towards login or registration first.

---

### Home Page — Logged In

<img width="900" alt="Home Page Logged in" src="https://github.com/user-attachments/assets/6d0de392-b1d0-4341-980a-11c86496d5a4" />

This version of the home page is shown after authentication. It replaces Sign Up/Login actions with Dashboard and Sign Out options, making the page more relevant for returning users.

The Dashboard button opens the personalised dashboard, while Sign Out ends the user session and returns the user to the logged-out state. The Explore Activities section remains visible so users can continue discovering supported activities.

---

### Sign Up Page

<img width="900" alt="Sign Up Page" src="https://github.com/user-attachments/assets/e49314ba-fc51-408f-99b3-621c54c56b36" />

This page allows new users to create an account using their full name, email, password, and confirm password. These fields are required so the system can validate the form before creating the account.

The password is hashed before being stored in the database, improving account security. A link is also provided for existing users to return to the login page.

---

### Login Page

<img width="900" alt="Login Page" src="https://github.com/user-attachments/assets/6b52a308-f0dc-4b44-87b4-cf826873e05a" />

This page allows existing users to access their account using their email and password. Successful login redirects users to the dashboard so they can quickly view their fitness summary and continue using protected features.

---

### Activities Page

<img width="900" alt="Activities Page" src="https://github.com/user-attachments/assets/a1b9b876-ca18-4ac5-bca5-ea71f19ec19e" />

This page allows users to view and manage their activity records. The Log Activity button opens the activity form, while the search bar allows users to find specific activity records.

Users can filter activities by type or status, apply the search/filter, or clear it to reset the view. Activities are separated into upcoming and past sections to make tracking clearer.

Each activity row includes key information such as date, type, duration, distance, visibility, and action buttons. Users can view activity details, open the edit form with existing details, or delete a selected activity.

---

### Log Activity Page

<img width="900" alt="Log Activity Page" src="https://github.com/user-attachments/assets/dfff0405-8ee2-4857-ad74-a881ffa0d2a4" />

This form allows users to record or update an activity by entering activity type, date, duration, distance, notes, and optional GPX route data.

The form also allows users to link an activity to an exercise plan, helping connect completed workouts with planned training goals. The activity visibility option lets users choose whether an activity is private or public. Public activities can appear in the community feed, while private activities remain hidden.

The Save Activity button stores the activity in the database, while Cancel returns users to the activities page without saving changes.

---

### Exercise Plans Page

<img width="900" alt="Exercise Plans Page" src="https://github.com/user-attachments/assets/cf3bbb56-1d2e-477f-800f-5ec24872c603" />

This page shows the user’s exercise plans and gives quick access to create a new plan. Summary cards show the total number of plans created and the number of active plans.

The plans table displays structured exercise programmes, including plan name, exercise type, frequency, target duration, status, sessions, and available actions. This supports users who want to organise their training rather than only logging individual activities.

---

### Create Plan Page

<img width="900" alt="Create Plan Page" src="https://github.com/user-attachments/assets/7cf02d7d-a552-45a3-9006-2e3a84e8dba3" />

This form allows users to create structured training plans with goals such as plan name, exercise type, frequency, session time, target distance, notes/goals, and active/inactive status.

The frequency and session time fields use dropdown-style inputs to make the plan more structured and easier to interpret. Plans can later be linked to logged activities, allowing users to connect their completed workouts with their planned training goals.

The Create Plan button saves the plan, while Cancel returns the user to the plans page without saving.

---

### Dashboard Page

<img width="900" alt="Dashboard Page" src="https://github.com/user-attachments/assets/dfa798bb-7e21-4713-8af5-ec6cbe330807" />

The dashboard provides a personalised summary of the user’s progress using real activity data from the database. It includes key statistics such as total workouts, total time, total distance, favourite activity, and total races.

The stat cards are designed to be clickable and can display charts or visual summaries. The dashboard also includes a search bar for activities, quick access to the Log Activity form, recent activity information, upcoming activities, and a View All button that opens the full Activities page.

---

### Community Feed Page

<img width="900" alt="Community Feed Page" src="https://github.com/user-attachments/assets/495afe07-8fe4-49b0-9bcc-9cc994a79713" />

The Community Feed was designed to support motivation and social engagement while still protecting privacy. Only activities marked as public appear in the feed; private activities do not appear.

Users can search for other FitTrack users by name, view matching results, and see their current friends list with names and emails. The Friends/Everyone toggle allows users to switch between viewing activities from friends only or activities from all public users.

Public activity cards display key workout details such as user name, activity type, date, duration, distance, and notes. The Log Activity button provides quick access to create a new workout.

---

### Race Tracker Page

<img width="900" alt="Race Tracker Page" src="https://github.com/user-attachments/assets/55c809df-df8d-423e-be85-886a6e14e5e9" />

This page supports users training for competitions by separating upcoming races from past races. Upcoming races display future events, while past races show completed races and results.

The page includes an Add Race button, a next race panel that highlights the nearest upcoming race, and race tables showing details such as sport, location, date, length, finish time, rank, record, edit, and delete actions.

The Race Tracker also supports personal best tracking and ranking based on similar races, helping competitive users monitor performance over time.

---

### Add Race Page

<img width="900" alt="Add Race Page" src="https://github.com/user-attachments/assets/6066a6d7-856f-424f-bcbb-2975840f018d" />

This form allows users to add upcoming or completed races. The race details section records sport/type, location, date, and race length. The date determines whether the race is treated as upcoming or past.

The optional result section allows users to enter a finish time for completed races. Personal best status is calculated automatically based on the user’s best finishing time. The Save Race button stores the race in the database, while Cancel returns without saving and Back returns to the Race Tracker page.