# API-Routes
This web app uses the following API routes to update the page without routing to a new page for a smooth user interface experience

## Comments
- A logged in user can add/update/delete their comment without a refresh/redirect
  - `POST /api/comments/:id`
  - `PUT /api/comments/:id`
  - `DELETE /api/comments/:id`

## Upvotes
- A logged in user can upvote a game with visible confirmation without causing a refresh/redirect
  - `POST /api/upvotes/:id`

## Likes
- A logged in user can like a comment with visible confirmation without causing a refresh/redirect
  - `POST /api/likes/:id`