# REST API Documentation

This API enables authenticated players to solve puzzles from external software applications.

All REST API endpoints are prefixed with `/api`.

---

## Authentication

This endpoint allows you to authenticate in Escapp and verify whether you are allowed to participate in an escape room at a given time.

### Request

| Method | Endpoint |
|--------|----------|
| `POST` | `/api/escapeRooms/:escapeRoomId/auth` |

| Key | Description |
|-----|-------------|
| `email` | User e-mail |
| `password` | User password |
| `token` | Instead of the password you can provide the user token |

Instead of the password you can provide the user token.

#### Sample request

```javascript
fetch("https://escapp.example.com/api/escapeRooms/1/auth", {
    "method": "POST",
    "body": JSON.stringify({
        "email": "student@school.edu",
        "password": "******"
    }),
    "headers": {
        "Content-type": "application/json",
        "Accept-Language": "es-ES"
    }
})
.then(res => res.json())
.then(res => console.log(res));
```

### Response

| Key | Possible values | Description |
|-----|-----------------|-------------|
| `code` | `OK` | Authentication successful and user can participate |
| `code` | `NOK` | Authentication failed or user cannot participate |
| `authentication` | Boolean | Whether the authentication parameters are correct or not |
| `participation` | `PARTICIPANT` | You are a participant of this escape room and the shift you signed up for is active |
| `participation` | `TOO_LATE` | You are a participant of this escape room but the shift you signed up for is finished or you have run out of time |
| `participation` | `NOT_ACTIVE` | You are a participant of this escape room but the shift you signed up for has not started yet |
| `participation` | `NOT_STARTED` | You are a participant of this escape room but you have not hit the start button on the Escapp platform or started via API |
| `participation` | `NOT_A_PARTICIPANT` | You are not a participant of this escape room |
| `participation` | `AUTHOR` | You are the author of this escape room |
| `token` | String | The authentication token you can use for the API |
| `erState` | Object | Object indicating the current state of the escape room for the team (see erState section below) |

#### Sample response

```javascript
{
    "code": "OK",
    "authentication": true,
    "token": "E2hXH9AfgQerUDUcWGae3h",
    "participation": "PARTICIPANT",
    "msg": "You are a participant of this escape room",
    "erState": {
        "puzzlesSolved": [
            {
                "order": 1,
                "name": "Puzzle 1",
                "msg": "OK",
                "solution": "answer123"
            }
        ],
        "hintsAllowed": true,
        "progress": 20,
        "score": 50
    }
}
```

---

## Start Participation

This endpoint allows you to start participating in an escape room without a need to hit the start button in Escapp.

### Request

| Method | Endpoint |
|--------|----------|
| `POST` | `/api/escapeRooms/:escapeRoomId/start` |

| Key | Description |
|-----|-------------|
| `email` | User e-mail |
| `password` | User password |
| `token` | Instead of the password you can provide the user token |

#### Sample request

```javascript
fetch("https://escapp.example.com/api/escapeRooms/1/start", {
    "method": "POST",
    "body": JSON.stringify({
        "email": "student@school.edu",
        "password": "******"
    }),
    "headers": {
        "Content-type": "application/json",
        "Accept-Language": "es-ES"
    }
})
.then(res => res.json())
.then(res => console.log(res));
```

### Response

| Key | Possible values | Description |
|-----|-----------------|-------------|
| `code` | `OK` | You have successfully started the escape room |
| `code` | `NOK` | Failed to start |
| `authentication` | Boolean | Whether the authentication parameters are correct or not |
| `participation` | `PARTICIPANT` | You have successfully started the escape room |
| `participation` | `TOO_LATE` | The shift you signed up for is finished or you have run out of time |
| `participation` | `NOT_ACTIVE` | The shift you signed up for has not started yet |
| `participation` | `NOT_A_PARTICIPANT` | You are not a participant of this escape room |
| `participation` | `AUTHOR` | You are the author of this escape room |
| `token` | String | The authentication token you can use for the API |
| `erState` | Object | Object indicating the current state of the escape room for the team |

#### Sample response

```javascript
{
    "code": "OK",
    "authentication": true,
    "token": "E2hXH9AfgQerUDUcWGae3h",
    "participation": "PARTICIPANT",
    "msg": "You are a participant of this escape room",
    "erState": {
        "puzzlesSolved": [],
        "hintsAllowed": true,
        "progress": 0,
        "score": 0
    }
}
```

---

## Submit Puzzle Solution

This endpoint allows you to solve puzzles remotely without a need to access Escapp's team interface. When the solution is correct, the puzzle is marked as solved.

### Request

| Method | Endpoint |
|--------|----------|
| `POST` | `/api/escapeRooms/:escapeRoomId/puzzles/:puzzleOrder/submit` |

**URL Parameters:**
- `escapeRoomId`: ID of the escape room
- `puzzleOrder`: Order number of the puzzle (1-based, e.g., 1 for the first puzzle, 2 for the second)

| Key | Description |
|-----|-------------|
| `email` | User e-mail |
| `password` | User password |
| `token` | Instead of the password you can provide the user token |
| `solution` | The answer to submit for the puzzle |

#### Sample request

```javascript
fetch("https://escapp.example.com/api/escapeRooms/1/puzzles/1/submit", {
    "method": "POST",
    "body": JSON.stringify({
        "email": "student@school.edu",
        "password": "*******",
        "solution": "1234"
    }),
    "headers": {
        "Content-type": "application/json"
    }
})
.then(res => res.json())
.then(res => console.log(res));
```

### Response

| Key | Possible values | Description |
|-----|-----------------|-------------|
| `code` | `OK` | The answer provided for the puzzle is correct |
| `code` | `NOK` | The answer provided for the puzzle is incorrect |
| `authentication` | Boolean | Whether the authentication parameters are correct or not |
| `participation` | String | Participation status (see Authentication section) |
| `correctAnswer` | Boolean | `true` if the answer provided is correct, `false` otherwise |
| `token` | String | The authentication token you can use for the API |
| `erState` | Object | Object indicating the current state of the escape room for the team |

#### Sample response

```javascript
{
    "code": "OK",
    "correctAnswer": true,
    "authentication": true,
    "token": "E2hXH9AfgQerUDUcWGae3h",
    "participation": "PARTICIPANT",
    "msg": "Correct answer!",
    "erState": {
        "puzzlesSolved": [
            {
                "order": 1,
                "name": "Puzzle 1",
                "msg": "Well done!",
                "solution": "1234"
            }
        ],
        "hintsAllowed": true,
        "progress": 20,
        "score": 50
    }
}
```

---

## Check Puzzle Solution

This endpoint allows you to check if a solution is correct **without marking the puzzle as solved**. This is useful for validation before final submission or for puzzles that require multiple attempts.

### Request

| Method | Endpoint |
|--------|----------|
| `POST` | `/api/escapeRooms/:escapeRoomId/puzzles/:puzzleOrder/check_solution` |

**URL Parameters:**
- `escapeRoomId`: ID of the escape room
- `puzzleOrder`: Order number of the puzzle (1-based)

| Key | Description |
|-----|-------------|
| `email` | User e-mail |
| `password` | User password |
| `token` | Instead of the password you can provide the user token |
| `solution` | The answer to check for the puzzle |

#### Sample request

```javascript
fetch("https://escapp.example.com/api/escapeRooms/1/puzzles/1/check_solution", {
    "method": "POST",
    "body": JSON.stringify({
        "email": "student@school.edu",
        "password": "*******",
        "solution": "1234"
    }),
    "headers": {
        "Content-type": "application/json"
    }
})
.then(res => res.json())
.then(res => console.log(res));
```

### Response

Same structure as the Submit Puzzle Solution endpoint. The key difference is that even if `correctAnswer` is `true`, the puzzle will NOT be marked as solved in the system.

---

## Get Tags

This endpoint returns a list of subject tags for autocomplete suggestions. This endpoint does not require authentication.

### Request

| Method | Endpoint |
|--------|----------|
| `GET` | `/api/tags` |

**Query Parameters:**
- `q` (optional): Search query to filter tags

#### Sample request

```javascript
fetch("https://escapp.example.com/api/tags?q=math")
.then(res => res.json())
.then(res => console.log(res));
```

### Response

Returns an array of tag strings matching the query.

#### Sample response

```javascript
["Mathematics", "Mathematical Logic", "Math Games"]
```

---

## erState Object

The `erState` object is included in most API responses and contains the current state of the escape room for the team:

| Property | Type | Description |
|----------|------|-------------|
| `puzzlesSolved` | Array | Array of puzzles completed by the team |
| `hintsAllowed` | Boolean | Whether the team can request any more hints |
| `progress` | Number | Percentage of puzzles solved (0-100) |
| `score` | Number | Total score of the participant according to the grading rubric |

Each puzzle in `puzzlesSolved` contains:

| Property | Type | Description |
|----------|------|-------------|
| `order` | Number | The puzzle order number |
| `name` | String | The puzzle title |
| `msg` | String | Success message displayed when solved |
| `solution` | String | The correct solution |

#### Sample erState

```javascript
{
    "erState": {
        "puzzlesSolved": [
            {
                "order": 1,
                "name": "The Secret Code",
                "msg": "Well done! You cracked the first code.",
                "solution": "ALPHA123"
            },
            {
                "order": 2,
                "name": "Hidden Message",
                "msg": "Excellent! You found the hidden message.",
                "solution": "ESCAPE"
            }
        ],
        "hintsAllowed": true,
        "progress": 40,
        "score": 75
    }
}
```

In this example:
- The team has solved 2 puzzles (out of 5, hence 40% progress)
- They can still request hints (`hintsAllowed: true`)
- Their current score is 75 points

---

## Error Handling

All API responses include a `code` field (`OK` or `NOK`) and a `msg` field with a human-readable message.

**HTTP Status Codes:**

| Code | Description |
|------|-------------|
| `200` | Success |
| `202` | Accepted (for start/auth when already participating or when user is author) |
| `401` | Unauthorized (invalid credentials or missing authentication) |
| `403` | Forbidden (not a participant, turn not active, etc.) |
| `404` | Not found (user, escape room, or puzzle not found) |
| `500` | Internal server error |

---

## Language Support

You can specify the preferred language for response messages by including the `Accept-Language` header in your requests:

```javascript
"headers": {
    "Content-type": "application/json",
    "Accept-Language": "es-ES"  // Spanish
}
```

Supported languages depend on the Escapp instance configuration (typically: `en`, `es`, `sr`).
