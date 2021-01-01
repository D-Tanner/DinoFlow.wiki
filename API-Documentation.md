### A resource for URLS, JSON requests and response bodies, and HTTP Response codes/verbs.

# Rest Api Format

| Model/Table       | APIS Constraint |
| :---------------- | :-------------- |
| `An Endpoint URL` | `Client-Server` |
| `HTTP method`     | `Stateless`     |
| `HTTP headers`    | `Cachable`      |
| `Body Data`       | `Layered`       |


curl https://api.DinoFlow.com/users \
-X POST \
-H "Authorization: PSQL connection key" \
-H "Content-Type: application/json" \
-d \

-   [Log In](#log-in) - `POST /api/session`
-   [Sign Up](#sign-up) - `POST /api/users`
-   [Log Out](#log-out) - `DELETE /api/session`
-   [Retrieve Single User](#retrieve-single-user) - `GET /api/users/:id`

`https://linuxize.com/post/curl-rest-api/#http-post`
`https://developer.okta.com/blog/2019/03/27/build-rest-api-with-node-and-postgres`

# HTTP GET
### The GET method requests a specific resource from the server.
| Model             | JSON Request | Queried Results
| :---------------- | :-------------- |:--------------  |
| `Users` | `$ curl https://Heroku.DinoFlow.com/users` |`$ curl https://Heroku.DinoFlow.com/users?userId=1` |
| `Questions`     | `$ curl https://Heroku.DinoFlow.com/questions``     | `$ curl https://Heroku.DinoFlow.com/questions?userId=1`|
| `Answers`    | `$ curl https://Heroku.DinoFlow.com/answers`      |`$ curl https://Heroku.DinoFlow.com/answers?userId=1` |
| `Votes`       | `$ curl https://Heroku.DinoFlow.com/votes`      | `$ curl https://Heroku.DinoFlow.com/votes?userId=1`|

# HTTP POST
### The POST method is used to create a resource on the server. If the resource exists, it is overridden.

# HTTP PUT
### The PUT method is used to update or replace a resource on the server. It replaces all data of the specified resource with the request data.

# HTTP PATCH
### The PUT method is used to make partial updates to the resource on the server.

# HTTP DELETE
### The DELETE method removes the specified resource from the server.

# Authentication
### API endpoint requires authentication access key

### Sign-in Session ID API

```
[
    {

        "namespace": "DinoFlow",
        "key": "user_id",
        "type": "number",
        "value" :

    }

]
```

_To Update or Delete, change the router.Method_

### Routing ID data API

-   [Retrieve Question](#retrieve-question) - `GET /api/users/question/:id`
-   [Retrieve Answer](#retrieve-answer) - `GET /api/users/answer/:id`
-   [Upvote Answer](#upvote-answer) -`PUT /api/users/answer/:id`
-   [Downvote Anwer](#downvote-answer) - `PUT /api/users/answer/:id`
-   [Search Question](#search-question) - `GET /api/users/question`

```
[

    {

    }

]
```

### Routing ID Search API

-   [Retrieve ID](#retrieve-id) - `GET /api/users/:id`

### Routing ID data HTTP

#### /home

#### /register

#### /login
