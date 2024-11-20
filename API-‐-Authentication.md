# Register User

This API endpoint registers a new user in the system.

## Endpoint

**`POST /auth/register`**

---

## Request Parameters

| Parameter  | Type   | Description                     |
|------------|--------|---------------------------------|
| `username` | String | The username for the new user.  |
| `password` | String | The password for the new user.  |

- Both `username` and `password` should be included in the request body as JSON.

---

## Response

### Successful Registration (`201 Created`)

Returns a JSON object containing the newly created user's details:

```json
{
  "username": "exampleUser",
  "token": "randomlyGeneratedToken",
  "uid": 1
}
```


### Error Responses

| Status Code       | Description                                    |
|-------------------|------------------------------------------------|
| `400 Bad Request` | Invalid username or password.                  |
| `409 Conflict`    | User already exists                            |
| `500 Internal Server Error` | Unexpected error during processing.  |

---
# Login User API

This API endpoint verifies a user's credentials and returns login information.

## Endpoint

**`POST /auth/login`**

---

## Request Parameters

| Parameter  | Type   | Description                     |
|------------|--------|---------------------------------|
| `username` | String | The username of the user.       |
| `password` | String | The password of the user.       |

- Both `username` and `password` should be included in the request body as JSON.

---

## Response

### Successful Login (`200 OK`)

Returns a JSON object containing the user's details:

```json
{
  "username": "exampleUser",
  "uid": 1,
  "token": "userAuthToken"
}
```

### Error Responses

| Status Code        | Description                                    |
|--------------------|------------------------------------------------|
| `401 Unauthorized` | Invalid username or password.                  |
| `500 Internal Server Error` | Unexpected error during processing.   |