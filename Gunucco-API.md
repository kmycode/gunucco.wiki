## API List

* [Application](#application)
* [User](#user)
* [Book](#book)
* [Chapter](#chapter)
* [Content](#content)
* [Content Media](#media)
* [BookPermission](#bookpermission)

# Authentication

# Book

## Getting user books

### Call

~~~~
GET /api/v1/user/{id}/books
~~~~

|Parameter|Description|
|---|---|
|`id`|User id|

### Returns

Array of Book.

### Note

|Column|Description|
|---|---|
|Authentication|Optional.|
|Server version|-|

## Getting a Book

### Call

~~~~
GET /api/v1/book/{id}
~~~~

|Parameter|Description|
|---|---|
|`id`|Book id|

### Returns

Book object.

### Note

|Column|Description|
|---|---|
|Authentication|Optional.|
|Server version|-|

## Getting book chapters

### Call

~~~~
GET /api/v1/book/{id}/chapters
~~~~

|Parameter|Description|
|---|---|
|`id`|Book id|

### Returns

Array of Chapter contains not only children but grandson or younger chapters.

### Note

|Column|Description|
|---|---|
|Authentication|Optional.|
|Server version|-|

## Getting book chapters (root only)

### Call

~~~~
GET /api/v1/book/{id}/chapters/root
~~~~

|Parameter|Description|
|---|---|
|`id`|Book id|

### Returns

Array of Chapter contains root chapters only.

### Note

|Column|Description|
|---|---|
|Authentication|Optional.|
|Server version|-|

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

Chapter object.

### Note

|Column|Description|
|---|---|
|Authentication|Optional. If authenticated and you have permissions, list contains user-only or private items.|
|Server version|-|

## Getting children chapters

### Call

~~~~
GET /api/v1/chapter/{id}/children
~~~~

|Parameter|Description|
|---|---|
|`id`|Parent Chapter id|

### Returns

Array of Chapter objects.

### Note

|Column|Description|
|---|---|
|Authentication|Optional. If authenticated and you have permissions, list contains user-only or private items.|
|Server version|-|

## Getting contents on a chapter

### Call

~~~~
GET /api/v1/chapter/{id}/contents
~~~~

|Parameter|Description|
|---|---|
|`id`|Chapter id|

### Returns

Array of ContentMediaPair objects.

### Note

|Column|Description|
|---|---|
|Authentication|Optional. If authenticated and you have permissions, you can get contents in private or user-only chapters.|
|Server version|-|