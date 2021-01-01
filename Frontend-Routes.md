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

Navigation bar, list of questions, details for specified question, question creation form, add an answer, upvote an answer, downvote an answer

### API Routes Used

-   [`GET /api/questions`](./API-Documentation#retrieve-all-questions)
-   [`GET /api/questions/:id`](./API-Documentation#retrieve-a-single-question)
-   [`POST /api/questions`](./API-Documentation#create-a-questions)
-   [`POST /api/questions/:id/answers`](./API-Documentation#add-an-answer)
-   [`POST /api/chirps/:id/upvote`](./API-Documentation#upvote-an-answer)
-   [`POST /api/chirps/:id/downvote`](./API-Documentation#downvote-an-answer)

