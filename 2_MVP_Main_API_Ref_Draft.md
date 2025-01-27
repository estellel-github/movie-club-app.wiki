# 2. MVP Main API Ref Draft

⚠️ **This is intended as an early draft version, in any case not the most up-to-date reference. For up-to-date status, refer to code / Swagger Docs if available.**

# Movie Club API Documentation

## Base URL

```
<http://localhost:3000/api>

```

## Authentication

The API uses JWT (JSON Web Token) for authentication. Protected endpoints require a valid JWT token in the Authorization header.

### Headers

```
Authorization: Bearer <your_jwt_token>

```

## Endpoints

### Authentication

### Register New User

```
POST /auth/register

```

**Request Body:**

```json
{
  "email": "string",
  "password": "string",
  "username": "string",
  "intro_msg": "string"
}

```

**Response:** `201 Created`

```json
{
  "message": "User registered successfully",
  "user": {
    "user_id": "string",
    "email": "string",
    "username": "string",
    "intro_msg": "string",
    "role": "user",
    "status": "active",
    "created_at": "timestamp",
    "updated_at": "timestamp"
  }
}

```

### Login

```
POST /auth/login

```

**Request Body:**

```json
{
  "email": "string",
  "password": "string"
}

```

**Response:** `200 OK`

```json
{
  "token": "string"
}

```

### User Management

### Get User Profile

```
GET /profile

```

**Authentication Required:** Yes

**Response:** `200 OK`

```json
{
  "user_id": "string",
  "username": "string",
  "intro_msg": "string",
  "role": "string",
  "status": "string",
  "created_at": "timestamp",
  "updated_at": "timestamp"
}

```

### Update User Profile

```
PATCH /profile/update

```

**Authentication Required:** Yes

**Request Body:**

```json
{
  "username": "string",
  "intro_msg": "string"
}

```

**Response:** `200 OK`

```json
{
  "message": "Profile updated successfully",
  "user": {
    "user_id": "string",
    "username": "string",
    "intro_msg": "string",
    "role": "string",
    "status": "string",
    "updated_at": "timestamp"
  }
}

```

### Delete User Account

```
DELETE /profile/delete

```

**Authentication Required:** Yes

**Response:** `204 No Content`

### Movies

### Get All Movies

```
GET /movies

```

**Response:** `200 OK`

```json
[
  {
    "movie_id": "string",
    "title": "string",
    "description": "string",
    "director": "string",
    "release_year": "number",
    "genre": "string",
    "language": "string",
    "runtime_minutes": "number",
    "cover_image_url": "string",
    "added_by_user_id": "string",
    "created_at": "timestamp",
    "updated_at": "timestamp"
  }
]

```

### Get Movie by ID

```
GET /movies/:id

```

**Response:** `200 OK`

```json
{
  "movie_id": "string",
  "title": "string",
  "description": "string",
  "director": "string",
  "release_year": "number",
  "genre": "string",
  "language": "string",
  "runtime_minutes": "number",
  "cover_image_url": "string",
  "added_by_user_id": "string",
  "created_at": "timestamp",
  "updated_at": "timestamp"
}

```

### Create Movie

```
POST /movies

```

**Authentication Required:** Yes

**Request Body:**

```json
{
  "title": "string",
  "description": "string",
  "director": "string",
  "release_year": "number",
  "genre": "string",
  "language": "string",
  "runtime_minutes": "number",
  "cover_image_url": "string"
}

```

**Response:** `201 Created`

### Update Movie

```
PATCH /movies/:id

```

**Authentication Required:** Yes

**Request Body:** (all fields optional)

```json
{
  "title": "string",
  "description": "string",
  "director": "string",
  "release_year": "number",
  "genre": "string",
  "language": "string",
  "runtime_minutes": "number",
  "cover_image_url": "string"
}

```

**Response:** `200 OK`

### Delete Movie

```
DELETE /movies/:id

```

**Authentication Required:** Yes

**Response:** `204 No Content`

### Events

### Get All Events

```
GET /events

```

**Response:** `200 OK`

```json
[
  {
    "event_id": "string",
    "title": "string",
    "description": "string",
    "date": "timestamp",
    "location": "string",
    "movie_id": "string",
    "host_id": "string",
    "max_attendees": "number",
    "created_at": "timestamp",
    "updated_at": "timestamp"
  }
]

```

### Get Event by ID

```
GET /events/:id

```

**Response:** `200 OK`

```json
{
  "event_id": "string",
  "title": "string",
  "description": "string",
  "date": "timestamp",
  "location": "string",
  "movie_id": "string",
  "host_id": "string",
  "max_attendees": "number",
  "created_at": "timestamp",
  "updated_at": "timestamp"
}

```

### Create Event

```
POST /events

```

**Authentication Required:** Yes

**Request Body:**

```json
{
  "title": "string",
  "description": "string",
  "date": "timestamp",
  "location": "string",
  "movie_id": "string",
  "max_attendees": "number"
}

```

**Response:** `201 Created`

### Update Event

```
PATCH /events/:id

```

**Authentication Required:** Yes

**Request Body:** (all fields optional)

```json
{
  "title": "string",
  "description": "string",
  "date": "timestamp",
  "location": "string",
  "max_attendees": "number"
}

```

**Response:** `200 OK`

### Delete Event

```
DELETE /events/:id

```

**Authentication Required:** Yes

**Response:** `204 No Content`

### RSVPs

### Create RSVP

```
POST /rsvps/:id

```

**Authentication Required:** Yes

**Response:** `201 Created`

```json
{
  "rsvp_id": "string",
  "event_id": "string",
  "user_id": "string",
  "status": "string",
  "priority": "number",
  "created_at": "timestamp"
}

```

### Get RSVPs for Event

```
GET /rsvps/:id

```

**Authentication Required:** Yes

**Response:** `200 OK`

```json
[
  {
    "rsvp_id": "string",
    "event_id": "string",
    "user_id": "string",
    "status": "string",
    "priority": "number",
    "created_at": "timestamp"
  }
]

```

### Update RSVP

```
PATCH /rsvps/:id

```

**Authentication Required:** Yes

**Request Body:**

```json
{
  "status": "string"
}

```

**Response:** `200 OK`

### Comments

### Get Comments by Event

```
GET /comments/:event_id

```

**Response:** `200 OK`

```json
[
  {
    "comment_id": "string",
    "event_id": "string",
    "user_id": "string",
    "content": "string",
    "created_at": "timestamp",
    "updated_at": "timestamp"
  }
]

```

### Create Comment

```
POST /comments

```

**Authentication Required:** Yes

**Request Body:**

```json
{
  "event_id": "string",
  "content": "string"
}

```

**Response:** `201 Created`

### Update Comment

```
PATCH /comments/:comment_id

```

**Authentication Required:** Yes

**Request Body:**

```json
{
  "content": "string"
}

```

**Response:** `200 OK`

### Delete Comment

```
DELETE /comments/:comment_id

```

**Authentication Required:** Yes

**Response:** `204 No Content`

### Admin Routes

### Suspend User

```
PATCH /admin/suspend/:userId

```

**Authentication Required:** Yes (Admin only)

**Response:** `200 OK`

```json
{
  "message": "User suspended successfully",
  "userId": "string"
}

```

### Update User Role

```
PATCH /admin/roles/:userId

```

**Authentication Required:** Yes (Admin only)

**Request Body:**

```json
{
  "role": "string"
}

```

**Response:** `200 OK`

```json
{
  "message": "Role updated successfully",
  "userId": "string",
  "role": "string"
}

```

## Error Responses

All endpoints may return the following error responses:

### 400 Bad Request

```json
{
  "error": "Error message describing the validation error"
}

```

### 401 Unauthorized

```json
{
  "error": "Authorization token missing or malformed"
}

```

### 403 Forbidden

```json
{
  "error": "Invalid token or insufficient permissions"
}

```

### 404 Not Found

```json
{
  "error": "Resource not found"
}

```

### 500 Internal Server Error

```json
{
  "error": "Internal Server Error"
}

```

## Data Types

### User Roles

- `user`
- `host`
- `admin`

### User Status

- `active`
- `suspended`

### RSVP Status

- `going`
- `waitlisted`
- `not going`

### Activity Types

- `User joined`
- `Event created`
- `Event updated`
- `Comment added`
- `RSVP updated`
- `Movie added`