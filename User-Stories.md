# User Stories

## Users

### Sign Up
- As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    - When I'm on the /signup page:
        - I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
        - I would like the website to log me in upon successful completion of the sign-up form.
            - Accord should take me to the `/servers` page so that I can browse servers to join
            - So that I can seamlessly access the site's functionality
    - When I enter invalid data on the sign-up form:
        - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        - So that I can try again without needing to refill forms I entered valid data into.

### Log In
- As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
    - When I'm on the /login page:
        - I would like to be able to enter my email and password on a clearly laid out form.
        - I would like the website to log me in upon successful completion of the lob-up form.
        - So that I can seamlessly access the site's functionality
    - When I enter invalid data on the log-up form:
        - I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
        - So that I can try again without needing to refill forms I entered valid data into.

### Demo Login
- As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
    - When I'm on either the /signup or /login pages:
        - I can click on a Demo User button to log me in and allow me access as a normal user.
            - So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out
- As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    - While on any page of the site:
        - I can log out of my account and be redirected to a page displaying popular servers.
            - So that I can easily log out to keep my information secure.


## Spending Plans

### View
- As a user, I want to browse different spending plans that other users have created.
    - When I'm on the `/plans/browse` page:
        - As an unregistered and unauthorized user:
            - I want to be able to view that user's monthly spendings and their notes

- As a logged in user: 
    - I want to be able to click a "My Plans" button that displays the spending plans that I have created

### Create
- As a registered user:
    - When I'm on the navbar:
        - I want to see the "Create a Plan" button to create my own spending plan
            - Upon creation, the newly created plan should appear in my list of plans

### Update
- As a registered user and a creator of a spending plan:
    - I want to be able to edit details about the plan
        - Such as adding new daily spendings
        - And any additional monthly income for that month

### Delete
- As a registered user and a creator of a spending plan:
    - I want to be able to delete the plan


## Tips

### View
- As a registered or unregistered user:
    - I want to be able to view the list of tips that other users have submitted on another user's spending plan

### Create
- As a registered user:
    - When I'm on another user's spending plan:
        - I want to be able to leave a tip on how they could manage their spendings or some other topic

### Update
- As a registered user:
    - When I'm on another user's spending plan:
        - I want to be able to edit tips that I have left
            - I would like to change details such as tip body

### Delete
- As a registered user:
    - When I'm on another user's spending plan:
        - I want to be able to delete tips that I have left


## Direct Messaging via Private Servers

### View
- As a registered user:
    - When I'm in my DM page with another user:
        - I want to be able to view direct messages that other users have sent me

### Create
- As a registered user:
    - When I'm in my DM page with another user:
        - I want to be able to initiate a direct message with another user and send them messages
            - Given their username
