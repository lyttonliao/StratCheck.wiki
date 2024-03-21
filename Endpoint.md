## Endpoints
| Method | URL Pattern | Action |
| :--- | :--- | :--- |
| GET | /v1/healthcheck | Show application health and version information |
| GET | /v1/strategies | Show the details of all movies |
| POST | /v1/strategies | Create a new strategy |
| GET | /v1/strategies/:id | Show the details of a specific strategy |
| PATCH | /v1/strategies/:id | Update the details of a specific strategy |
| DELETE | /v1/strategies/:id | Delete a specific strategy |
| POST | /v1/users | Register a new user |
| PUT | /v1/users/activated | Activate a specific user |
| PUT | /v1/users/password | Update the password for a specific user |
| POST | /v1/tokens/authentication | Generate a new authentication token |
| POST | /v1/tokens/password-reset | Generate a new password-reset token |
| GET | /debug/vars | Display application metrics |
| POST | /v1/users/:id/watchlist | Create a new watchlist |
| GET | /v1/users/:id/watchlist/:id | Show the details of a user's specific watchlist |
