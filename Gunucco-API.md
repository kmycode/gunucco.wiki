## API List

* [Server](#server)
* [User](#user)
* [Book](#book)
* [Chapter](#chapter)
* [Content](#content)
* [Content Media](#media)
* [BookPermission](#bookpermission)

# Server

## Getting server version number

~~~~
GET /api/v1/server/version
~~~~

Returns [[ApiMessage|Gunucco Objects#apimessage]] object. Server version is returned as `message` property in that object.

|Column|Description|
|---|---|
|Authentication|Not need.|
|Scope|-|
|Server version|since 0.1.0|

# User

## Creating new user

~~~~
POST /api/v1/user/create
~~~~

|Parameter|Description|
|---|---|
|`id`|User text id|
|`password`|User password|

Returns [[User|Gunucco Objects#user]] object.

This call is enabled in **Debug mode only**.

|Column|Description|
|---|---|
|Authentication|Not need.|
|Scope|-|
|Server version|since 0.1.0|

## Deleting current user

~~~~
DELETE /api/v1/user/delete
~~~~

Returns [[ApiMessage|Gunucco Objects#apimessage]] object.

|Column|Description|
|---|---|
|Authentication|Requested.|
|Scope|WriteUserDangerousIdentity|
|Server version|since 0.1.0|

## Logining with id and password

~~~~
POST /api/v1/user/login/idandpassword
~~~~

|Parameter|Description|
|---|---|
|`id`|User text id|
|`password`|User password|

Returns [[AuthorizationToken|Gunucco Objects#authorizationtoken]] object.

|Column|Description|
|---|---|
|Authentication|Not need.|
|Scope|-|
|Server version|since 0.1.0|

## Getting user books

~~~~
GET /api/v1/user/{id}/books
~~~~

|Parameter|Description|
|---|---|
|`id`|User id|

Returns array of [[Book|Gunucco Objects#book]] objects.

|Column|Description|
|---|---|
|Authentication|Optional.|
|Scope|Read|
|Server version|since 0.1.0|

# Book

## Getting a Book

~~~~
GET /api/v1/book/{id}
~~~~

|Parameter|Description|
|---|---|
|`id`|Book id|

Returns [[Book|Gunucco Objects#book]] object.

|Column|Description|
|---|---|
|Authentication|Optional.|
|Scope|Read|
|Server version|since 0.1.0|

## Getting book chapters

~~~~
GET /api/v1/book/{id}/chapters
~~~~

|Parameter|Description|
|---|---|
|`id`|Book id|

Returns array of [[Chapter|Gunucco Objects#chapter]] objects contains not only children but grandson or younger chapters.

|Column|Description|
|---|---|
|Authentication|Optional.|
|Scope|Read|
|Server version|since 0.1.0|

## Getting book chapters (root only)

~~~~
GET /api/v1/book/{id}/chapters/root
~~~~

|Parameter|Description|
|---|---|
|`id`|Book id|

Returns array of [[Chapter|Gunucco Objects#chapter]] objects contains root chapters only.

|Column|Description|
|---|---|
|Authentication|Optional.|
|Scope|Read|
|Server version|since 0.1.0|

# Chapter

## Getting a chapter

~~~~
GET /api/v1/chapter/{id}
~~~~

|Parameter|Description|
|---|---|
|`id`|Chapter id|

Returns [[Chapter|Gunucco Objects#chapter]] object.

|Column|Description|
|---|---|
|Authentication|Optional. If authenticated and you have permissions, list contains user-only or private items.|
|Scope|Read|
|Server version|since 0.1.0|

## Getting children chapters

~~~~
GET /api/v1/chapter/{id}/children
~~~~

|Parameter|Description|
|---|---|
|`id`|Parent Chapter id|

Returns array of [[Chapter|Gunucco Objects#chapter]] objects.

|Column|Description|
|---|---|
|Authentication|Optional. If authenticated and you have permissions, list contains user-only or private items.|
|Scope|Read|
|Server version|since 0.1.0|

## Getting contents on a chapter

~~~~
GET /api/v1/chapter/{id}/contents
~~~~

|Parameter|Description|
|---|---|
|`id`|Chapter id|

Returns array of [[ContentMediaPair|Gunucco Objects#contentmediapair]] objects.

|Column|Description|
|---|---|
|Authentication|Optional. If authenticated and you have permissions, you can get contents in private or user-only chapters.|
|Scope|Read|
|Server version|since 0.1.0|