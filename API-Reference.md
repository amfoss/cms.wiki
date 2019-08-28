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

## Attendance

### Log Attendance
```graphql
mutation($username: String!, $password: String!, $start: DateTime!, $end: DateTime!, $token: String!, $list: String!)
{
  LogAttendance(username: $username, password: $password, start: $start, end: $end, token: $token, list: $list)
  {
    id
  }
}
```
