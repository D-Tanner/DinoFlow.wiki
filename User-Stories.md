# Login
##### As an unauthorized user or guest, I want to be able to view and search for questions/answers and login through a form so that I can track and view my website activity and posts.

### Questions
* Will the user enter a username or an e-mail address to login?
  * The user will enter a valid e-mail/password combination to login
* Which route(s) will be used for login?
  * The user will login via the `/login` route
* Which route(s) will the user be redirected to after successful login?
  * The user will be redirected to the homepage located at the `/` route
* What will happen if the user attempts to login with an e-mail that does not yet exist in the database?
  * The user will see an error message on the page, `Invalid e-mail or password`
* What will happen if the user attempts to login with an incorrect password?
  * The user will see an error message on the page, `Invalid e-mail or password`

### Acceptance Criteria

1. Given that I'm an unauthorized user and
   * When I'm on the /login route
   * Then I am presented with a login form with e-mail and password fields and a "Login" button to submit the form.
2. When I fill out and submit the form with an incorrect e-mail/password combination by pressing Enter or the "Login" button
   * Then I am presented with a red error message that states, `Invalid e-mail or password`.
3. When I fill out and submit the form with an e-mail that does not exist in the database by pressing Enter or the "Login" button
   * Then I am presented with a red error message that states, `Invalid e-mail or password`.
4. When I fill out and submit the form with a valid e-mail/password combination by pressing Enter or the "Login" button
   * Then I will be redirected to the `/` route (homepage)
5. Given that I am a logged-in/authorized user
   * When I refresh the homepage at the `/` route
   * Then I will see a "Logout" hyperlink at the top of the page
6. Given that I am a logged-out/unauthorized user
   * When I navigate to the homepage at the `/` route
   * Then I will see a "Login" hyperlink at the top of the page

# Signup
### Questions
### Acceptance Criteria

# Demo User
### Questions
### Acceptance Criteria

# Ask a question
### Questions
### Acceptance Criteria

# Answer a question 
### Questions
### Acceptance Criteria

# Upvote/downvote an answer
### Questions
### Acceptance Criteria

# Upvote/downvote a question 
### Questions
### Acceptance Criteria

# Search for questions
### Questions
### Acceptance Criteria