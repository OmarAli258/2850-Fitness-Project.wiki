# System Design

The fitness training web application follows a typical web application architecture consisting of a frontend interface, backend application logic, and a database for storing user data.

---

## Architecture Overview

The system is divided into three main components:

**Frontend**  
Provides the user interface where users interact with the application.

**Backend**  
Handles the application logic, user authentication, activity management, and statistics processing.

**Database**  
Stores persistent data such as user accounts, activities, and race records.

---

## Frontend

The frontend provides the visual interface for the system. A consistent navigation bar is used across all pages to allow users to easily move between sections of the application.

Main pages include:

- Login / Register
- Dashboard
- Log Activity
- Activities
- Statistics

Each page focuses on a specific user task such as logging workouts or viewing activity history.

---

## Backend

The backend processes user requests and manages system functionality.

Key responsibilities include:

- User authentication
- Recording activities
- Managing planned workouts
- Generating statistics
- Handling race information

The backend is implemented using Kotlin with the Ktor framework, which provides the server and routing functionality for the web application.

---

## Database

The database stores all system data including:

- User accounts
- Activity records
- Planned workouts
- Race information

This data allows the system to track user progress and generate training statistics.