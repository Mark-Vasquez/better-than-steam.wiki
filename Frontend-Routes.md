# User-facing routes

## `/login`
### Log in page
This page displays a log in form
- `GET /login`
- `POST /login`

## `/signup`
### Sign up page
This page displays a signup form
- `GET /signup`
- `POST /signup`

## `/logout`
This logs out a logged-in user and reroutes the user to the '/' page
- `POST /logout`

## `/`
This page displays the games with corresponding upvote counts, as well as the buttons for login/signup.
- `GET /games/:id/votes`
- `POST /games/:id/votes`

## `/games/:id`
This gives user functionality to select a game on the homepage and upvote/comment
- `GET /games/:id`
- `POST /games/:id/comments`
- `GET /games/:id/comments`
- `GET /games/:id/votes`
- `POST /games/:id/votes`

## Bonus: `/users/:id/delete`
This bonus function allows the logged-in user to delete their account
- `POST /users/:id/delete`
 