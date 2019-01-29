## Authorisation APIs

### Generate JWT Auth Token
Generates an authorisation token for the user
```graphql
mutation TokenAuth($username: String!, $password: String!) {
  tokenAuth(username: $username, password: $password) {
    token
    refreshToken
  }
}
```
Read more about [Authorisation APIs](https://django-graphql-jwt.domake.io/en/stable/quickstart.html)

## Attendance APIs

### RegisterAttendance API
Creates or updates the attendance record for the authorised user with the given `session_start` and `session_end` times specified in ISO 8601 timestamp.

```graphql
mutation registerAttendance($token: String!, $session_start: DateTime!, $session_end: DateTime!)
{
  RegisterAttendance(token:$token,sessionStart:$session_start,sessionEnd: $session_end)
  {
    id
  }
}
```