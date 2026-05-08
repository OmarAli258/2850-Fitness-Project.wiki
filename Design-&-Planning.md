# System Design

FitTrack follows a standard web application structure with a frontend, backend, and database layer. The project is built with Flask and is organised into separate folders for routes, templates, static files, and database logic so the codebase stays easier to manage.

---

## Architecture Overview

The system is divided into three main parts:

**Frontend**  
The frontend is what users see and interact with. It includes pages, forms, buttons, navigation links, activity tables, dashboard cards, and visual elements.

**Backend**  
The backend handles the main application logic. This includes authentication, activity logging, exercise plans, dashboard statistics, the community feed, GPX uploads, and race tracking.

**Database**  
The database stores the application data, such as user accounts, activities, plans, race records, GPX route data, and public/private activity settings.

---

## Frontend

The frontend provides the visual interface for FitTrack. A consistent navigation bar is used across the app so users can move easily between the main pages.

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

Each page is designed around a specific user task, such as creating an account, logging an activity, checking progress, creating a training plan, sharing public activities, or recording race results.

The frontend uses HTML, CSS, and JavaScript. CSS is used to keep the dark/yellow visual style consistent, while JavaScript supports interactive features such as dashboard charts and dynamic behaviour.

---

## Backend

The backend is built with Python and Flask. It processes user requests and connects the frontend to the database.

Key responsibilities include:

- Registering and logging in users
- Hashing passwords before storing them
- Managing logged-in sessions
- Creating, viewing, editing, searching, filtering, and deleting activities
- Managing exercise plans
- Generating dashboard statistics
- Handling public/private activity visibility
- Displaying public activities in the community feed
- Handling GPX route uploads
- Managing upcoming and past races
- Recording race results and personal bests

The backend is organised using Flask blueprints. This separates features such as authentication, activities, dashboard, plans, feed, and race tracking into different route files, making the project easier to maintain.

---

## Database

The database stores the data needed for FitTrack to work properly. The project originally used SQLite for early local testing, but later moved to PostgreSQL so the team could use a shared database.

The database stores:

- User accounts
- Hashed passwords
- Activity records
- Exercise plans
- GPX route data
- Public/private activity visibility
- Race records
- Race results and personal best status

This allows the system to provide personalised fitness tracking, dashboard statistics, activity history, exercise planning, public activity sharing, and race tracking.

The database connection uses a `DATABASE_URL` stored in a `.env` file, which keeps private connection details out of the main codebase.

---

## Application Structure

The project is organised into the following main folders and files:

```text
app.py
routes/
data/
templates/
static/