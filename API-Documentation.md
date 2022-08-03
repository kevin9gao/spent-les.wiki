
# User Auth
### GET /auth
  * authenticates user
### POST /auth/login
  * Logs a user in
### GET /auth/logout
  * Logs a user out
### POST /auth/signup
  * Creates a new user and logs them in
### GET /auth/unauthorized
  * Returns unauthorized JSON when flask-login authentication fails

# Users
### GET /users
  * Returns a list of all signed-up users
### GET /users/:userId
  * Returns a single user with userId

# Spending Plans
### GET /plans
  * Returns a list of all spending plans
### GET /plans/:plan_id
  * Returns a single spending plan
### POST /plans
  * Creates a new spending plan
### PUT /plans/:plan_id
  * Updates the plan with plan_id
### Delete /plans/:plan_id
  * Deletes the plan with plan_id

# Spendings
### GET /spendings/:spending_id
  * Returns a single spending (i.e. one transaction log)
### POST /spendings
  * Creates a new spending
### PUT /spendings/:spending_id
  * Updates a spending
### Delete /spendings/:spending_id
  * Deletes the spending with spending_id

# Tips
### GET /tips/:tip_id
  * Returns tip with tip_id
### POST /tips
  * Creates a new tip on a user's spending plan
### PUT /tips/:tip_id
  * Updates the tip with tip_id
### DELETE /tips/:tip_id
  * Deletes the tip with tip_id

# Direct Messages
### GET /dms/:userId
  * Returns all the direct messages sent by user with userId
### POST /dms
  * Sends and saves to the database a direct message that the logged in user sent
