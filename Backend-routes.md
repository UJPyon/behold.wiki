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

### `projects`
* `GET /api/projects` - returns all projects
* `SHOW /api/projects/:id` - returns a specific projects
* `POST /api/projects/:id` - creates a new projects
* `PATCH /api/projects/:id` - edit a projects

### `comments`
* `POST /api/projects/:project_id/comments` - posts a comment to a project
* `DELETE /api/projects/:project_id/comments` - removes a comment from a project

### `appreciations`
* `POST /api/projects/:projects_id/appreciations` - appreciate a project
* `DELETE /api/projects/:projects_id/appreciations` - remove appreciation of a project
