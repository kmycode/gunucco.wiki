Some apis need access token. You can get token by authenticating.

# Authenticating user

## Method 1: Login with text id and password

You can login only REST API.

~~~~
POST /api/v1/user/login/idandpassword
~~~~

Go [[Gunucco API]] to get this API detail.  
This API returns [[AuthorizationToken|Gunucco Objects#authorizationtoken]]. You can use `token` property in the object.  
However, this method always return `LegacyFull` [[scope|Gunucco Objects#scope]]. The client cannot specify scope.  
The access token expires in 1 day.

## Method 2: OAuth

Now developing...

# Call apis with access token

When call REST API, add a HTTP header named `Authorization` and set the following value.

~~~~
Bearer {access token}
~~~~

## About the difference between two downloading media api

There are two apis downloading media. `/api/v1/download/media/{path}` api gets access token by `Authorization` header. On one hand, `/api/v1/download/media/{path}/token?token={token}` api gets access token by the uri.