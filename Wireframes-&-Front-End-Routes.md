# Wireframes


# Front End Routes

### Log In
- Modal: 
  - email, username, password
  - link for "/signup" to sign up

### Log Out
- Button displayed on every page in the nav bar

## Spending Plans
- `GET /plans/:planId`
  - Route that leads to a specific plan created by a user

- `GET /plans/new`
  - Leads to a form that users can fill out to create a new plan

- `GET /plans/browse`
  - Page that renders a list of plans that other users have created

## Tips
- `GET /plans/:planId/tips`
  - Displays tips that other users have left on a plan
  - Displays a form that a logged in user may fill out to leave a tip on a plan

## Direct Messages
- `GET /dms/:userId`
  - Displays a user's DM history with another user
  - Displays a form to send new DM's

