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

## Status Updates
```graphql
mutation($data: [StatusInput]!, $token:String!)
{
  FetchDailyStatusUpdates(data: $data, token: $token)
  {
    ids
  }
}
```
