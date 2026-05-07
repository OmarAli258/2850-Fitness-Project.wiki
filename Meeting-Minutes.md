# Meeting Minutes

## Meeting 1

Date: 23/02/2026

Attendees:
- Omar
- Ben
- Justin
- Ibrahim
- Safyan

### Discussion
- Reviewed the project requirements.
- Assigned initial team roles.
- Began working on Week 1 tasks (User Requirements, Wireframes, Database Diagram).

### Actions
- Omar: Create Personas and set up the GitHub repository.
- Ben: Prepare User Stories.
- Justin: Design wireframes.
- Ibrahim & Safyan: Design the database diagram.

---

## Meeting 2 – Product Owner Meeting

Date: 26/02/2026

Attendees:
- Omar
- Ben
- Justin
- Ibrahim
- Safyan
- Product Owner

### Discussion
- Met with the product owner to clarify the project requirements.
- Presented our initial ideas for the system structure and main features.
- Discussed how the web application should support activity tracking, statistics, and race recording.
- Asked questions to confirm our understanding of the project goals.

### Outcome
- The product owner confirmed that our planned approach and system structure were appropriate.
- The team scheduled a follow-up meeting to review progress.

---

## Meeting 3

Date: 05/03/2026

Attendees:
- Omar
- Justin
- Safyan

### Discussion
- Reviewed progress from the first meeting and checked the status of assigned tasks.
- Set up the GitHub repository structure, including the README, Wiki, and project board.
- Discussed the layout and structure of the web application.
- Looked at existing fitness web applications for design inspiration.

### Outcome
- Agreed on the initial structure of the web application pages.
- GitHub documentation and project management tools were set up.
- Set a date to begin development.


***

## Meeting 4

Date: 10/3/2026

Attendees:
- Omar
- Ben
- Justin
- Safyan

### Discussion
- Discussed the implementation approach using Ktor for the backend.
- Reviewed updates made to the GitHub Wiki documentation.
- Explored and tested some frameworks and tools for the project.
- Discussed the overall project structure and development workflow.

### Outcome
- Agreed to proceed with the Ktor implementation for the web application.
- Wiki documentation has been updated with the latest planning information.
- Initial frameworks and tools were set up for development.
- Planned to begin active development of features in the following week.

***

## Meeting 5

Date: 17/03/2026

Attendees:
- Omar
- Justin
- Ibrahim
- Safyan

### Discussion
- Began development of the web application.
- Decided to switch from Kotlin (Ktor) to Python (Flask) for the backend.
- Discussed reasons for the change, focusing on simplicity and familiarity.
- Confirmed project structure and workflow using GitHub.
- Assigned tasks for each team member based on features.

### Outcome
- Agreed to use Flask as the backend framework for development.
- Each team member started working on their assigned tasks.
- Development is carried out using separate feature branches.
- Changes will be committed to individual branches and merged into the main branch via pull requests.

***

## Meeting 6

Date: 28/04/2026

Attendees:
- Omar
- Justin
- Safyan
- Ibrahim

### Discussion
- Continued development and integration of the web application.
- Merged Omar’s dashboard and homepage UI with Justin’s authentication and activity logging features.
- Resolved Git merge conflicts between branches, particularly in `app.py` and shared files.
- Updated the project so the homepage and dashboard use Flask templates instead of plain HTML.
- Tested the login, sign-up, dashboard, homepage, and activity routes after merging.
- Identified remaining improvements, including database persistence, real dashboard statistics, UI consistency, and improved activity pages.

### Outcome
- Successfully merged the main working features into the `main` branch.
- Confirmed that login, sign-up, homepage, dashboard, and activities are working.
- Agreed that the next focus will be improving UI consistency and connecting dashboard statistics to real activity data.
- Noted that database storage still needs to be implemented or considered as a future improvement.

## Meeting 7

Date: 07/05/2026

Attendees:
- Omar
- Justin
- Safyan
- Ibrahim

### Discussion
- Carried out final testing across the main pages before submission.
- Tested sign-up, login, logout, dashboard, activities, exercise plans, community feed, and race tracker functionality.
- Checked that user authentication works correctly, including password hashing and session handling.
- Reviewed database connection and confirmed that the application connects to the PostgreSQL database using the `.env` file.
- Fixed and reviewed minor last-minute issues, including route errors, missing dependencies, and Git tracking problems with generated files.
- Updated GitHub documentation, including the README, Wiki pages, personas, wireframes, class diagram, system design, and design decisions.
- Reviewed Wireframes V2 to ensure they reflect the current application features and user interactions.
- Checked GitHub structure, pull requests, commits, and repository organisation before submission.

### Outcome
- Confirmed that the main application features are working and ready for final review.
- Updated the GitHub Wiki so the documentation better matches the final developed system.
- Confirmed that generated files such as `.env`, database files, and cache files should not be committed.
- Agreed to focus on final checks, small UI fixes, and ensuring the repository is clean before submission.