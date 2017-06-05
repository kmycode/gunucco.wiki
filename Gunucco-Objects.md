## Objects
Objects are returned as json object.
* [User](#user)
* [UserSessionData](#usersessiondata)
* [OauthCode](#oauthcode)
* [AuthorizationToken](#authorizationtoken)
* [Book](#book)
* [Chapter](#chapter)
* [Content](#content)
* [Media](#media)
* [ContentMediaPair](#contentmediapair)
* [ApiMessage](#apimessage)
## Enums
Enum values are returned as integer.
* [Scope](#scope)
* [ContentType](#contenttype)
* [MediaType](#mediatype)
* [MediaSource](#mediasource)
* [MediaExtension](#mediaextension)
* [PublishRange](#publishrange)

## Objects Overview

### User

An unit of chapters and contents.

|Name|Type|Description|
|---|---|---|
|`id`|int|User id to get or update the user.|
|`text_id`|string|User text id to login or exchange user information.|
|`is_email_validated`|bool|Is this user validated e-mail sent while signup.|
|`name`|string|User name to display.|
|`description`|string|User description to display.|
|`is_anonymous`|bool|Is this user anonymous. In most cases false is set, but rarely true is set especially web client.|

### UserSessionData

An unit of user session data.

|Name|Type|Description|
|---|---|---|
|`id_hash`|string|Hashed session id.|
|`expire`|date-time|The date-time the session will be expired.|
|`scope`|[Scope](#scope)|The scope of the session.|

### OauthCode

An unit of oauth code data.

|Name|Type|Description|
|---|---|---|
|`code`|string|The oauth code.|
|`scope`|[Scope](#scope)|The scope which this code will provide after user authorizing on web client.|
|`expire`|date-time|The date-time the code will be expired. (It's not access token which created by this code)|
|`oauth_uri`|string|The uri user can authorize and activate the oauth code.|

### AuthorizationToken

An unit of authorization data.

|Name|Type|Description|
|---|---|---|
|`id`|int|User id. (In GunuccoSharp, this property name is `UserId`.)|
|`text_id`|string|User text id. (In GunuccoSharp, this property name is `TextId`.)|
|`token`|string|Access token to call apis needed authentication. (In GunuccoSharp, this property name is `AccessToken`.)|
|`scope`|[Scope](#scope)|The scope of access token.|

### Book

An unit of chapters and contents.

|Name|Type|Description|
|---|---|---|
|`id`|int|Book id to get or update the book.|
|`name`|string|Book title.|
|`created`|date-time|The date-time the book created.|

### Chapter

An unit of contents. Can have children.

|Name|Type|Description|
|---|---|---|
|`id`|int|Chapter id to get or update the chapter.|
|`parent_id`|int|Parent chapter id.|
|`book_id`|int|Book containing the chapter id.|
|`name`|string|Chapter title.|
|`public_range`|[PublishRange](#publishrange)|The chapter range of publish.|

### Content

A part of chapter. Can have Text or image.

|Name|Type|Description|
|---|---|---|
|`id`|int|Content id to get or update the content.|
|`content_type`|[ContentType](#contenttype)|Content type. (In GunuccoSharp, this property name is `Type`.)|
|`order`|int|Content order in a chapter. Small number of order is displayed first.|
|`text`|string|Detail of text content. If image content, empty set.|
|`created`|date-time|A date-time the content created.|
|`last_modified`|date-time|A date-time the content last updated.|

### Media

A partner of content.

|Name|Type|Description|
|---|---|---|
|`id`|int|Media id.|
|`content_id`|int|The id of content which this media is related.|
|`media_data`|string|Not used. Will be removed future.|
|`type`|[MediaType](#mediatype)|Media type.|
|`extension`|[MediaExtension](#mediaextension)|Media extension.|
|`media_source`|[MediaSource](#mediasource)|Media source. (In GunuccoSharp, this property name is `Source`.)|
|`uri`|string|Uri to download media.|

### ContentMediaPair

A pair of content and media.

|Name|Type|Description|
|---|---|---|
|`content`|[Content](#content)|Content object.|
|`media`|[Media](#media)|Media object.|

### ApiMessage

The result of executing api.

|Name|Type|Description|
|---|---|---|
|`status_code`|int|HTTP status code.|
|`message`|string|A message.|

## Enums Overview

### Scope

The authorization scope.

|Name|Value|Description|Available with oauth|
|---|---|---|---|
|`None`|0|No scope is set. Client gets only 'loginable with this information'.|yes|
|`ReadUserIdentity`|1|Enable getting user id, name, description or so on only to identity user.|yes|
|`Read`|2|Enable getting the user's private chapters and contents.|yes|
|`Write`|4|Enable writing book, chapter, content or so on items.|yes|
|`WriteUserIdentity`|8|Enable writing user data.|yes|
|`WriteUserDangerousIdentity`|16|Enable deleting user or changing password.<br>**Notice:** If you exercise the scope, you need `WriteUserIdentity` separately. In GunuccoSharp, this scope value is `24` which contains `WriteUserIdentity` scope.|yes|
|`WebClient`|-|This scope is gaven web client only.|no|
|`LegacyFull`|7|Enable `ReadUserIdentity`, `Read` and `Write` scope. This is gaven when user logins using text id and password, not oauth.|yes|

### ContentType

|Name|Value|Description|
|---|---|---|
|`Text`|101|Text content.|
|`Image`|102|Image content.|
|`Html`|103|Html content.|

### MediaType

|Name|Value|Description|
|---|---|---|
|`Image`|101|Image media.|

### MediaSource

The location where media data is saved.

|Name|Value|Description|
|---|---|---|
|`Self`|101|Media file is under the Gunucco server management.|
|`Outside`|102|Media file is in irrelevant server. Depends on the server setting, this value may not be allowed. (Default setting: not allowed)|

### MediaExtension

The media extension. HTTP mime-type is using this value.

|Name|Value|Description|
|---|---|---|
|`Outside`|100|If media source is outside, this value is set.|
|`Png`|101||
|`Jpeg`|102||
|`Gif`|103||

### PublishRange

The range of publishing chapters and contents.

|Name|Value|Description|
|---|---|---|
|`All`|101|Anonymous can read.|
|`UserOnly`|201|Only logined user can read.|
|`Private`|501|Only users having permission to write that item can read.|