# Database Schema and Backend Routes

## Database Schema

![Database Schema](https://raw.githubusercontent.com/chrisoney/character-feedback-wiki/main/assets/db_schema.png)


## Backend Routes

### Users
`GET /api/users/`
* Returns the information for all users

`GET /api/users/:id`
* Returns the information for one user

### Sessions
`GET /api/auth/`
`POST /api/auth/signup`
`POST /api/auth/login`
`DELETE /api/auth/`

### Systems
`GET /api/systems/`
`POST /api/systems/`
`GET /api/systems/:id`
`DELETE /api/systems/:id`

### Characters
`GET /api/characters/`
`POST /api/characters/`
`GET /api/characters/:id`
`PUT /api/characters/:id`
`DELETE /api/characters/:id`
`POST /api/characters/:id/comments/`

### Comments
`PUT /api/comments/:id`
`DELETE /api/comments/:id`

### Images
`POST /api/images/`
`DELETE /api/characters/:id`