# Testing Plan
This section outlines the testing completed for the FitTrack fitness training web application. The goal of testing is to make sure the system works correctly, handles user input safely, and protects the main user routes.
The project includes a `pytest`-based automated test suite inside the `tests/` folder. These tests use a temporary SQLite test database instead of the live Neon PostgreSQL database, allowing the application to be tested safely without changing real user data.

## Testing Tools
Testing is supported by `pytest`, which is included in `requirements.txt`.
Tests can be run using:
```bash
pytest
```

## Test Environment
The shared test setup is stored in `tests/conftest.py`

This file sets up the testing environment by providing:
- A temporary SQLite test database stored as `tests/test.db`
- Test versions of the main database tables, including users, activities, races, plans, activity_likes, activity_comments, plan_adherence, and friendships
- A patched database connection so the Flask app uses the test database during testing
- A Flask test client for making fake HTTP requests without running the server
- An authenticated client fixture that simulates a logged-in user

This allows tests to run independently from the shared PostgreSQL database.

## Security and Validation Testing
Security and validation tests are stored in `tests/test_security.py`

These tests check that protected routes redirect unauthenticated users to `/login`.

Protected routes tested include:
- `/dashboard`
- `/activities`
- `/activities/new`
- Activity deletion routes

The tests also check SQL injection safety for the login form, including attempts through the email field, password field, and more complex payloads such as UNION SELECT.

Activity validation is also tested. Invalid activity inputs are rejected, including:
- Negative duration
- Negative distance
- Zero duration
- Empty activity form
- Missing activity type
- Excessive duration over 8 hours

## Integration Testing
Integration tests are stored in `tests/test_integration.py`

These tests check that complete user flows work correctly across routes and the database.

The integration tests cover:
- Successful user registration redirects to the dashboard
- Registration creates a user record in the database
- Successful login redirects to the dashboard
- Invalid login details show an error message
- Login with a non-existent user shows an error message
- Creating an activity saves it to the database
- Creating an activity redirects to the activities page
- The activities page displays newly created activities
- Deleting an activity removes it from the database
- Deleting an activity redirects back to the activities list

## Overall Testing Coverage
The current automated tests cover:
- Authentication flow
- Login and signup behaviour
- Session-protected routes
- SQL injection safety for login
- Activity creation, viewing, and deletion
- Activity input validation
- Test database setup and isolation

## Manual Testing
Manual testing was also used to check the main user experience and confirm that the application worked as expected in the browser.

Key manual testing scenarios included:
- Creating a new account
- Logging in and logging out
- Checking that protected pages require login
- Logging a new activity
- Viewing activity history
- Searching and filtering activities
- Checking dashboard statistics
- Creating exercise plans
- Viewing the community feed
- Adding and viewing races

## Testing Reflection
The automated tests helped check important parts of the system without using the live Neon PostgreSQL database. This was useful because testing directly on the shared database could accidentally change real application data.
Using a temporary SQLite test database allowed the team to test routes, validation, authentication, and database behaviour safely. The main focus was on the most important user flows: signing up, logging in, protecting routes, validating activity inputs, and creating or deleting activities.