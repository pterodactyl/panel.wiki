# Authentication
In order to use the panel's API you must first request a temporary authentication token used to identify you in further requests. This token is a [`JSON Web Token`](https://jwt.io) (JWT) and expires after `1 Hour`.

When making requests to authenticated routes you must pass the token by using the `Authorization` header with a `Bearer` trait (e.g. `Authorization: Bearer <token>`).

## POST /auth/login

### Parameters
```json
{
    "email": "widget@widgets.com",
    "password": "widgetWonder1"
}
```

### Responses
**`HTTP/200`** — Returns the JSON Web Token to be used in future requests.
```json
{
    "token": "ay10eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOjEsImlzcyI6Imh0dHA6XC9cL3B0ZXJvZGFjdHlsLmFwcFwvYXBpXC9hdXRoXC9sb2dpbiIsImlhdCI6MTQ1MjgyNzI1OCwiZXhwIjoxNDUyODMwODU4LCJuYmYiOjE0NTI4MjcyNTgsImp0aSI6IjhjZWE0ZjczMGY0ZWNiMTJjNjIyMzNlMzJkODljOWZhIn0.YDIFtQJNvSNygal6KR1EoQkTqWthyDaFaxvnKNgA-qM"
}
```

**`HTTP/401`** — Unauthorized response; occurs when not enough data is passed, no account with those credentials exists on the system, or the account exists but is not a `root_admin` in the database.
```json
{
    "message": "401 Unauthorized",
    "status_code": 401
}
```

## POST /auth/validate
_You must send the JWT in the `Authorization` header to access this route properly._

### Responses
**`HTTP/204`** — Response when you are currently authenticated with the API using the JWT.

**`HTTP/401`** — Response when the token is invalid or has expired.