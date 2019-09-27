# Backend Routes

## HTML
* GET / StaticPagesController#root

## API Endpoints
### `users`
* `SHOW /api/users/:id` - returns the user's information and portfolios
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `portfolios`
* `GET /api/portfolios` - returns all portfolios
* `SHOW /api/portfolios/:id` - returns a specific portfolio
* `POST /api/portfolios/:id` - creates a new portfolio
* `PATCH /api/portfolios/:id` - edit a portfolio

### `comments`
* `POST /api/portfolios/:portfolio_id/comments` - posts a comment to a portfolio
* `DELETE /api/portfolios/:portfolio_id/comments` - removes a comment from a portfolio

### `appreciations`
* `POST /api/portfolios/:portfolio_id/appreciations` - appreciate a portfolio
* `DELETE /api/portfolios/:portfolio_id/appreciations` - remove appreciation of a portfolio
