# NAFR API Contract

## Overview

This document defines the REST API contract for the NAFR (Note-taking App) backend service. The API uses magic link authentication and provides endpoints for user management and note operations.

## Base URL

```
https://api.nafr.app/v1
```

## Authentication

The API uses magic link authentication with session-based authorization:

1. **Magic Link Request**: User provides email, receives magic link via email
2. **Magic Link Verification**: User clicks link, receives session cookie
3. **Session-based Requests**: All subsequent requests use session cookie for authentication

### Session Management

- Sessions are stored in secure HTTP-only cookies
- Session TTL: 30 days (configurable)
- Session invalidation on logout or expiration

## Content Types

- **Request**: `application/json`
- **Response**: `application/json`

## Standard Response Format

### Success Response

```json
{
  "success": true,
  "data": <response_data>,
  "message": "Optional success message"
}
```

### Error Response

```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human readable error message",
    "details": "Optional additional details"
  }
}
```

## HTTP Status Codes

- `200 OK` - Request successful
- `201 Created` - Resource created successfully
- `400 Bad Request` - Invalid request data
- `401 Unauthorized` - Authentication required or invalid
- `403 Forbidden` - Insufficient permissions
- `404 Not Found` - Resource not found
- `409 Conflict` - Resource conflict (e.g., duplicate email)
- `422 Unprocessable Entity` - Validation errors
- `429 Too Many Requests` - Rate limit exceeded
- `500 Internal Server Error` - Server error

## Rate Limiting

- **Magic Link Requests**: 5 requests per email per hour
- **General API**: 1000 requests per session per hour
- Rate limit headers included in responses:
  - `X-RateLimit-Limit`
  - `X-RateLimit-Remaining`
  - `X-RateLimit-Reset`

---

## Authentication Endpoints

### Request Magic Link

**POST** `/auth/magic-link/request`

Request a magic link to be sent to the provided email address.

**Request Body:**

```json
{
  "email": "user@example.com"
}
```

**Response:**

```json
{
  "success": true,
  "message": "Magic link sent to your email"
}
```

**Error Responses:**

- `400` - Invalid email format
- `429` - Rate limit exceeded

### Verify Magic Link

**POST** `/auth/magic-link/verify`

Verify a magic link token and establish a session.

**Request Body:**

```json
{
  "token": "magic_link_token_from_email"
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "user": {
      "id": "user_uuid",
      "email": "user@example.com",
      "created_at": "2024-01-01T00:00:00Z",
      "last_login_at": "2024-01-01T00:00:00Z"
    },
    "session": {
      "expires_at": "2024-01-31T00:00:00Z"
    }
  },
  "message": "Login successful"
}
```

**Error Responses:**

- `400` - Invalid or malformed token
- `401` - Token expired or invalid
- `404` - Token not found

### Logout

**POST** `/auth/logout`

Invalidate the current session.

**Response:**

```json
{
  "success": true,
  "message": "Logged out successfully"
}
```

### Get Current User

**GET** `/auth/me`

Get information about the currently authenticated user.

**Response:**

```json
{
  "success": true,
  "data": {
    "id": "user_uuid",
    "email": "user@example.com",
    "created_at": "2024-01-01T00:00:00Z",
    "last_login_at": "2024-01-01T00:00:00Z"
  }
}
```

**Error Responses:**

- `401` - Not authenticated

---

## Notes Endpoints

### List Notes

**GET** `/notes`

Retrieve all notes for the authenticated user.

**Query Parameters:**

- `page` (optional): Page number (default: 1)
- `limit` (optional): Items per page (default: 20, max: 100)
- `search` (optional): Search term for title and content
- `sort` (optional): Sort order (`created_at`, `updated_at`, `title`) (default: `updated_at`)
- `order` (optional): Sort direction (`asc`, `desc`) (default: `desc`)

**Response:**

```json
{
  "success": true,
  "data": {
    "notes": [
      {
        "id": "note_uuid",
        "title": "My First Note",
        "content": "This is the content of my note",
        "created_at": "2024-01-01T00:00:00Z",
        "updated_at": "2024-01-01T00:00:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 1,
      "total_pages": 1
    }
  }
}
```

### Get Note

**GET** `/notes/{id}`

Retrieve a specific note by ID.

**Response:**

```json
{
  "success": true,
  "data": {
    "id": "note_uuid",
    "title": "My First Note",
    "content": "This is the content of my note",
    "created_at": "2024-01-01T00:00:00Z",
    "updated_at": "2024-01-01T00:00:00Z"
  }
}
```

**Error Responses:**

- `404` - Note not found
- `403` - Note belongs to another user

### Create Note

**POST** `/notes`

Create a new note.

**Request Body:**

```json
{
  "title": "My New Note",
  "content": "This is the content of my new note"
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "id": "note_uuid",
    "title": "My New Note",
    "content": "This is the content of my new note",
    "created_at": "2024-01-01T00:00:00Z",
    "updated_at": "2024-01-01T00:00:00Z"
  },
  "message": "Note created successfully"
}
```

**Error Responses:**

- `400` - Invalid request data
- `422` - Validation errors

### Update Note

**PUT** `/notes/{id}`

Update an existing note.

**Request Body:**

```json
{
  "title": "Updated Note Title",
  "content": "Updated content of the note"
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "id": "note_uuid",
    "title": "Updated Note Title",
    "content": "Updated content of the note",
    "created_at": "2024-01-01T00:00:00Z",
    "updated_at": "2024-01-01T12:00:00Z"
  },
  "message": "Note updated successfully"
}
```

**Error Responses:**

- `400` - Invalid request data
- `404` - Note not found
- `403` - Note belongs to another user
- `422` - Validation errors

### Delete Note

**DELETE** `/notes/{id}`

Delete a note.

**Response:**

```json
{
  "success": true,
  "message": "Note deleted successfully"
}
```

**Error Responses:**

- `404` - Note not found
- `403` - Note belongs to another user

---

## User Endpoints

### Update User Profile

**PUT** `/users/me`

Update the current user's profile information.

**Request Body:**

```json
{
  "email": "newemail@example.com"
}
```

**Response:**

```json
{
  "success": true,
  "data": {
    "id": "user_uuid",
    "email": "newemail@example.com",
    "created_at": "2024-01-01T00:00:00Z",
    "last_login_at": "2024-01-01T00:00:00Z"
  },
  "message": "Profile updated successfully"
}
```

**Error Responses:**

- `400` - Invalid request data
- `409` - Email already in use
- `422` - Validation errors

### Delete User Account

**DELETE** `/users/me`

Delete the current user's account and all associated data.

**Request Body:**

```json
{
  "confirmation": "DELETE"
}
```

**Response:**

```json
{
  "success": true,
  "message": "Account deleted successfully"
}
```

**Error Responses:**

- `400` - Missing or invalid confirmation

---

## Data Models

### User

```json
{
  "id": "uuid",
  "email": "string (email format)",
  "created_at": "datetime (ISO 8601)",
  "last_login_at": "datetime (ISO 8601)"
}
```

### Note

```json
{
  "id": "uuid",
  "title": "string (max 255 characters)",
  "content": "string (max 10000 characters)",
  "created_at": "datetime (ISO 8601)",
  "updated_at": "datetime (ISO 8601)"
}
```

### Magic Link Token

```json
{
  "token": "string (32 character random string)",
  "email": "string (email format)",
  "expires_at": "datetime (ISO 8601, 15 minutes from creation)",
  "used": "boolean"
}
```

---

## Validation Rules

### Email

- Must be valid email format
- Maximum 255 characters
- Case insensitive

### Note Title

- Required
- Maximum 255 characters
- Cannot be empty or whitespace only

### Note Content

- Optional (can be empty)
- Maximum 10,000 characters

### Magic Link Token

- 32 character random string
- Expires after 15 minutes
- Single use only
- Rate limited per email

---

## Security Considerations

1. **Magic Link Security**:

   - Tokens are cryptographically random
   - Short expiration time (15 minutes)
   - Single use only
   - Rate limited to prevent abuse

2. **Session Security**:

   - HTTP-only cookies
   - Secure flag in production
   - SameSite protection
   - Configurable expiration

3. **Data Protection**:

   - All user data is isolated by user ID
   - No cross-user data access
   - Input validation and sanitization

4. **Rate Limiting**:
   - Magic link requests limited per email
   - General API rate limiting per session
   - Progressive backoff for repeated violations

---

## Error Codes

| Code                    | Description                            |
| ----------------------- | -------------------------------------- |
| `INVALID_EMAIL`         | Email format is invalid                |
| `EMAIL_REQUIRED`        | Email field is required                |
| `MAGIC_LINK_RATE_LIMIT` | Too many magic link requests           |
| `INVALID_TOKEN`         | Magic link token is invalid or expired |
| `TOKEN_NOT_FOUND`       | Magic link token not found             |
| `TOKEN_ALREADY_USED`    | Magic link token already used          |
| `UNAUTHORIZED`          | Authentication required                |
| `FORBIDDEN`             | Insufficient permissions               |
| `NOTE_NOT_FOUND`        | Note not found                         |
| `NOTE_ACCESS_DENIED`    | Note belongs to another user           |
| `TITLE_REQUIRED`        | Note title is required                 |
| `TITLE_TOO_LONG`        | Note title exceeds maximum length      |
| `CONTENT_TOO_LONG`      | Note content exceeds maximum length    |
| `EMAIL_ALREADY_EXISTS`  | Email address already in use           |
| `CONFIRMATION_REQUIRED` | Account deletion confirmation required |
| `VALIDATION_ERROR`      | General validation error               |
| `INTERNAL_ERROR`        | Internal server error                  |
