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
```json
{
	  "token": "<user's own token>",
	  "session_start": "<ISO DateTime>",
  	  "session_end": "<ISO DateTime>"
}
```

## Status Updates API

### FetchDataStatusUpdates API

```graphql
mutation FetchDataStatusUpdates($data: [StatusInput]!, $date: Date!, $token: String!)
{
  FetchDailyStatusUpdates(data:$data,date:$date,token:$token)
  {
    ids
  }
}
```
```json
{ 
  "date": "<date of status updates in ISO Date>",
  "token": "<token of staff level user>",
  "data": [
    {
      "timestamp": "<ISO DateTime>",
      "username": "<username>",
      "status": "<status update content>"
    }
  ]
}
```