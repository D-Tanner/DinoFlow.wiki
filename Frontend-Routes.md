User-facing routes

## `/login`

Log In Page

### API Routes Used

-   [`POST /api/session`](./API-Documentation#sign-up)

## `/signup`

Sign Up page

### API Routes Used

-   [`POST /api/users`](./API-Documentation#sign-up)

## `/home`

Authentication required to access

Navigation bar, list of questions, question creation form

### API Routes Used

-   [`GET /api/questions`](./API-Documentation#retrieve-all-questions)
-   [`POST /api/questions`](./API-Documentation#create-a-questions)
-   [`POST /api/questions/:id/answers`](./API-Documentation#add-an-answer)
-   [`DELETE /api/questions/:id/answers`](./API-Documentation#delete-an-answer)

## `/question/:id`

Authentication required to access

Navigation bar, details for specified question, question edit form, question
delete button

### API Routes Used

-   [`GET /api/questions`](./API-Documentation#retrieve-a-single-question)
-   [`POST /api/questions/:id/answers`](./API-Documentation#answer-a-question)
-   [`DELETE /api/questions/:id/answers`](./API-Documentation#delete-an-answer)
