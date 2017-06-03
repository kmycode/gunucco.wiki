Some apis need access token. You can get token by authenticating.

# Authenticating user

## Method 1: Login with text id and password

You can login only REST API.

~~~~
POST /api/v1/user/login/idandpassword
~~~~

Go [[Gunucco API]] to get this API detail.  
This API returns [[AuthorizationToken|Gunucco Objects#authorizationtoken]]. You can use `token` property in the object.  
However, this method always return `LegacyFull` [[scope|Gunucco Objects#scope]]. The client cannot specify scope. If you want to specify any scope, use oauth.  
The access token expires in 1 day.

## Method 2: OAuth

You can login with oauth authorization.

### Step 1: Creating oauth code

To authenticate, the client need an oauth code. The client can create oauth code with following call:

~~~~
GET /api/v1/user/login/oauthcode/create
~~~~

The api detail: [[Getting new oauth code|Gunucco API#getting-new-oauth-code]]. The client need to specify scopes to call target APIs.  
The call returns [[OauthCode|Gunucco objects#oauthcode]].

### Step 2: Opening browser and let user do authorization

OauthCode object contains `oauth_uri` property. It will have value: `https://gunucco.net/web/oauth?code=code`. Open browser and navigate to the uri.

### Step 3: Getting access token by oauth code

After user authorize at the step2 uri, the client get access token by authorized oauth code.

~~~~
POST /api/v1/user/login/oauthcode
~~~~

The api detail: [[Logining with oauth code|Gunucco API#logining-with-oauth-code]].  
The api returns [[AuthorizationToken|Gunucco Objects#authorizationtoken]]. You can use `token` property in the object.  
The access token expires in 1 day.

# Call apis with access token

When call REST API, add a HTTP header named `Authorization` and set the following value.

~~~~
Bearer {access token}
~~~~

## About the difference between two downloading media api

There are two apis downloading media. `/api/v1/download/media/{path}` api gets access token by `Authorization` header. On one hand, `/api/v1/download/media/{path}/token?token={token}` api gets access token by the uri.