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
mutation($username: String!, $password: String!, $time: DateTime!, $secret: String!, $list: String!)
{
  LogAttendance(username: $username, password: $password,time: $time, secret: $secret, list: $list)
  {
    id
  }
}
```

### Leave Record
```graphql
mutation RecordLeaveToday($userId: String!, $reason: String!, $type: String!, $botToken: String!, $token: String!)
        {
          RecordLeaveToday(userId: $userId, reason: $reason, type: $type, botToken: $botToken, token: $token)
          {
            id
          }
        }

```
