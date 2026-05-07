# Retrospectives

## Week 1 Retrospective

### What went well

During the first week, the team was able to understand the project brief and identify the main purpose of the fitness training application. We discussed the basic system requirements, including activity logging, activity history, statistics, and race tracking. The team also began thinking about potential users of the system, which helped guide the early personas, user stories, and job stories.

### What could be improved

At this stage, the project was still quite broad, so some features were not clearly prioritised yet. The team could have spent more time deciding which features were essential for the basic system and which should be treated as advanced or optional. This would have helped avoid uncertainty later in development.

### Next Steps

The next step is to develop clearer requirements, create initial wireframes, and divide tasks between team members. The team should also begin setting up the GitHub repository, project board, and Wiki so that planning and development work can be properly documented.

---

## Week 2 Retrospective

### What went well

The team made progress on the early design and planning work. Personas, user stories, and job stories were created to better understand the different types of users the system should support. Initial wireframes were also developed to show the basic layout of the application pages, such as the home page, login/sign-up pages, dashboard, and activity logging page.

### What could be improved

Some of the early designs were still quite basic and did not fully show how users would interact with the system. More annotations could have been added to explain buttons, navigation, forms, and user flows. The team also needed to make sure that the wireframes linked clearly to the personas and user stories.

### Next Steps

The next step is to begin implementing the core application structure and decide on the technology stack. The team should also refine the wireframes and start planning how the frontend, backend, and database will connect.

---

## Week 3 Retrospective

### What went well

Development of the web application began, and the team made progress on setting up the project structure. Flask was used for the backend, with separate route files and templates to organise the application. Core pages such as login, sign-up, dashboard, home, and activity pages started to take shape. GitHub was also used to manage branches and track development progress.

### What could be improved

There were some issues with merging work between branches, especially where multiple team members edited the same files. This showed that the team needed a clearer Git workflow and better communication before merging changes. Some files also needed to be organised more consistently to avoid duplicated or conflicting code.

### Next Steps

The team should continue implementing the core features, especially authentication, activity logging, and dashboard functionality. It is also important to test each route after merging and make sure the application remains stable.

---

## Week 4 Retrospective

### What went well

The system became more functional during this stage. Login and sign-up were developed further, activity logging was improved, and dashboard statistics started to connect more closely to real user data. The team also worked on improving the user interface so that the pages looked more consistent and professional.

### What could be improved

The database setup needed more attention. Early development used local data and SQLite, which worked for testing but caused issues when trying to share data across the team. There were also some problems with generated files such as database files and cache files being tracked by Git, which created unnecessary conflicts.

### Next Steps

The next step is to improve database persistence, clean up Git tracking, and make sure generated files are ignored properly. The team should also continue testing the main user flows, especially sign-up, login, activity logging, and dashboard statistics.

---

## Week 5 Retrospective

### What went well

The team made important progress by improving database integration and connecting more features to persistent storage. Authentication was improved with password hashing, making user accounts more secure. Additional features such as exercise plans, community feed, GPX upload support, and race tracking were also developed or integrated into the wider system.

### What could be improved

As more features were added, the project became more complex. This created more dependency issues, such as missing packages and environment variables. The team also had to adapt when the database moved from SQLite to PostgreSQL, which required clearer setup instructions and better documentation.

### Next Steps

The team should update the README and Wiki to reflect the current setup, including dependencies, `.env` usage, PostgreSQL, and the main system features. More final testing should also be carried out across all main pages.

---

## Final Retrospective

### What went well

By the final stage, the team had developed a more complete fitness tracking system with authentication, activity logging, dashboard statistics, exercise plans, community feed, GPX upload support, and race tracking. The project also improved significantly from the initial design, with Wireframes V2 showing a clearer and more detailed version of the final application.

### What could be improved

The main challenge was managing integration between different team members’ work. Merge conflicts, changing database setups, and missing dependencies caused delays. In future, the team could improve by agreeing on clearer branching rules, reviewing pull requests more carefully, and documenting setup changes immediately.

### Final Reflection

Overall, the project progressed from a basic fitness tracking idea into a more complete web application. The team gained experience working with Flask, databases, GitHub collaboration, documentation, and user-centred design. Although the development process had technical challenges, the final system better reflects the project brief and supports a wider range of user needs.