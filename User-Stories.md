# User Authentication

## Sign Up:

As a new user, I want to be able to create an account so that I can access the communication features.

Acceptance Criteria:

* When logged out, I should see a "Log In" button in the navigation bar.
* Upon clicking the "Log In" button, I should be directed to a Log In form.
* At the bottom of the form, there should be a hyperlink labeled "Register" if I have no account.
* Upon clicking the "Register" hypertext, I should be directed to a "Create an account" form.
* The page should include a field asking for an email.
* The email validation should check for the "@" symbol and a domain.
* There should be an error message under the field if the email does not pass validation or if there is none given.
* The rest of the form should ask for a username and password.
* All fields are required for successful signup.
* There should be error messages for each field if they do not pass validations.
* If there are any validations, the "Sign Up" button should be disabled.
* Upon successful signup, I should be logged in and redirected to the dashboard or home page.

## Log in:

As a registered user, I want to be able to log in to my account securely to access my the servers I am a member of.

Acceptance Criteria:
  
* Upon clicking the "Log In" button, I should be directed to a Log In form.
* The page should include a field asking for a username or email to log in as well as a field asking for a password.
* The form should include a "Demo User" button. Upon clicking this button, the user should be logged in to a "demo" account.
* I should be able to use either my username or email alongside my password to log in.
* If the email or username entered does not exist in the database, or the password is entered incorrectly, there should be error text that says "Email/Username and/or password credentials are invalid".
* If email/username or password does not pass validations, the error messages should appear below each incorrect field after user attempts to log in.
* After a successful login, I should be redirected dashboard or home page.

## Log out:

As a registered user, I want to be able to log out of my account securely to ensure security of my information.

Acceptance Criteria:
* User profile should have a "User Settings" button where I am redirected to my account settings.
* The settings page should have my email, username and a "Log Out" button.
* After logging out, I should be redirected to the landing page.

## Home Page

As a logged in user, I should have a home page that gives me an overview of all the servers I am a part of, my username alongside the "User Settings" button, and any direct messages.

Acceptance Criteria:
I should see a list of servers I have joined on the left.
I should see
