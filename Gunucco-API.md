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

## Get user books

### Call

~~~~
GET /api/v1/book/get/user/{id}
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

## Get a Book

### Call

~~~~
GET /api/v1/book/get/{id}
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

# Chapter

## Get a chapter

### Call

~~~~
GET /api/v1/chapter/get/{id}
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