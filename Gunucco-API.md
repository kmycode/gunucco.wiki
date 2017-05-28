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

### Call

~~~~
GET /api/v1/server/version
~~~~

### Returns

[[ApiMessage|Gunucco Objects#apimessage]] object.

### Note

|Column|Description|
|---|---|
|Authentication|Not need.|
|Scope|Read|
|Server version|since 0.1.0|

# User

## Creating new user

### Call

~~~~
POST /api/v1/user/create
~~~~

### Returns

[[User|Gunucco Objects#user]] object.

### Note

This call is **Debug mode only**.

|Column|Description|
|---|---|
|Authentication|Not need.|
|Scope|-|
|Server version|since 0.1.0|

## Deleting new user

### Call

~~~~
DELETE /api/v1/user/delete
~~~~

### Returns

[[ApiMessage|Gunucco Objects#apimessage]] object.

### Note

Delete current user. Cannot do other user.

|Column|Description|
|---|---|
|Authentication|Requested.|
|Scope|WriteUserDangerousIdentity|
|Server version|since 0.1.0|

## Logining with id and password

### Call

~~~~
POST /api/v1/user/login/idandpassword
~~~~

|Parameter|Description|
|---|---|
|`id`|User text id|
|`password`|User password|

### Returns

[[AuthorizationToken|Gunucco Objects#authorizationtoken]] object.

### Note

|Column|Description|
|---|---|
|Authentication|Not need.|
|Scope|-|
|Server version|since 0.1.0|

## Getting user books

### Call

~~~~
GET /api/v1/user/{id}/books
~~~~

|Parameter|Description|
|---|---|
|`id`|User id|

### Returns

Array of [[Book|Gunucco Objects#book]] objects.

### Note

|Column|Description|
|---|---|
|Authentication|Optional.|
|Scope|Read|
|Server version|since 0.1.0|

# Book

## Getting a Book

### Call

~~~~
GET /api/v1/book/{id}
~~~~

|Parameter|Description|
|---|---|
|`id`|Book id|

### Returns

[[Book|Gunucco Objects#book]] object.

### Note

|Column|Description|
|---|---|
|Authentication|Optional.|
|Scope|Read|
|Server version|since 0.1.0|

## Getting book chapters

### Call

~~~~
GET /api/v1/book/{id}/chapters
~~~~

|Parameter|Description|
|---|---|
|`id`|Book id|

### Returns

Array of [[Chapter|Gunucco Objects#chapter]] objects contains not only children but grandson or younger chapters.

### Note

|Column|Description|
|---|---|
|Authentication|Optional.|
|Scope|Read|
|Server version|since 0.1.0|

## Getting book chapters (root only)

### Call

~~~~
GET /api/v1/book/{id}/chapters/root
~~~~

|Parameter|Description|
|---|---|
|`id`|Book id|

### Returns

Array of [[Chapter|Gunucco Objects#chapter]] objects contains root chapters only.

### Note

|Column|Description|
|---|---|
|Authentication|Optional.|
|Scope|Read|
|Server version|since 0.1.0|

# Chapter

## Getting a chapter

### Call

~~~~
GET /api/v1/chapter/{id}
~~~~

|Parameter|Description|
|---|---|
|`id`|Chapter id|

### Returns

[[Chapter|Gunucco Objects#chapter]] object.

### Note

|Column|Description|
|---|---|
|Authentication|Optional. If authenticated and you have permissions, list contains user-only or private items.|
|Scope|Read|
|Server version|since 0.1.0|

## Getting children chapters

### Call

~~~~
GET /api/v1/chapter/{id}/children
~~~~

|Parameter|Description|
|---|---|
|`id`|Parent Chapter id|

### Returns

Array of [[Chapter|Gunucco Objects#chapter]] objects.

### Note

|Column|Description|
|---|---|
|Authentication|Optional. If authenticated and you have permissions, list contains user-only or private items.|
|Scope|Read|
|Server version|since 0.1.0|

## Getting contents on a chapter

### Call

~~~~
GET /api/v1/chapter/{id}/contents
~~~~

|Parameter|Description|
|---|---|
|`id`|Chapter id|

### Returns

Array of [[ContentMediaPair|Gunucco Objects#contentmediapair]] objects.

### Note

|Column|Description|
|---|---|
|Authentication|Optional. If authenticated and you have permissions, you can get contents in private or user-only chapters.|
|Scope|Read|
|Server version|since 0.1.0|