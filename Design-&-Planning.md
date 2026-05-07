# System Design

The FitTrack web application follows a typical web application architecture made up of a frontend interface, backend application logic, and a database layer for storing user data. The system is built using Flask and is organised into separate route, template, static, and data files to keep the project structure clear.

---

## Architecture Overview

The system is divided into three main components:

**Frontend**  
Provides the user interface where users interact with the application through pages, forms, buttons, navigation links, activity tables, dashboard cards, and visual elements.

**Backend**  
Handles the application logic, including user authentication, activity management, exercise plans, dashboard statistics, community feed behaviour, GPX upload handling, and race tracking.

**Database**  
Stores persistent data such as user accounts, activities, exercise plans, public feed data, GPX route information, and race records.

---

## Frontend

The frontend provides the visual interface for the system. A consistent navigation bar is used across the application so users can move between the main sections easily.

Main pages include:

- Home page
- Sign Up and Login pages
- Dashboard
- Activities page
- Log / Edit Activity page
- Exercise Plans page
- Create Plan page
- Community Feed
- Race Tracker
- Add Race page

Each page focuses on a specific user task, such as creating an account, logging a workout, viewing activity history, creating a training plan, checking dashboard progress, sharing public activities, or recording race information.

The frontend is built using HTML, CSS, and JavaScript. CSS is used to create a consistent dark/yellow visual style, while JavaScript supports interactive features such as dashboard charts and dynamic page behaviour.

---

## Backend

The backend processes user requests and manages the main system functionality. It is implemented using Python and the Flask framework.

Key responsibilities include:

- Registering and logging in users
- Hashing passwords before storing them
- Managing Flask sessions for logged-in users
- Creating, viewing, editing, searching, filtering, and deleting activities
- Managing exercise plans
- Generating dashboard statistics
- Handling public/private activity visibility
- Displaying public activities in the community feed
- Handling GPX route upload support
- Managing upcoming and past races
- Recording race results and personal bests

The backend is organised using Flask blueprints, which separate different areas of functionality into route files. This makes the application easier to maintain because authentication, activities, dashboard, plans, feed, and race tracking can be handled in separate parts of the codebase.

---

## Database

The database stores all persistent system data. The project originally used SQLite during early development because it was simple for local testing. The system later moved to PostgreSQL so that the team could connect to a shared database.

The database stores:

- User accounts
- Hashed passwords
- Activity records
- Exercise plans
- GPX route data
- Public/private activity visibility
- Race records
- Race results and personal best status

This data allows the system to provide personalised fitness tracking, dashboard statistics, activity history, exercise planning, public activity sharing, and race tracking.

The database connection is handled through a `DATABASE_URL` stored in a `.env` file. This keeps sensitive connection details outside the main codebase.

---

## Application Structure

The project is organised into the following main folders and files:

```text
app.py
routes/
data/
templates/
static/