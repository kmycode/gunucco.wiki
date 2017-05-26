## Objects
Objects are returned as json object.
* [User](#user)
* [AuthenticationToken](#authenticationtoken)
* [Book](#book)
* [Chapter](#chapter)
* [Content](#content)
* [Media](#media)
* [ContentMediaPair](#contentmediapair)
## Enums
Enum values are returned as integer.
* [TargetType](#targettype)
* [ContentType](#contenttype)
* [MediaType](#mediatype)
* [MediaExtension](#mediaextension)
* [PublishRange](#publishrange)
* [MediaSource](#mediasource)

## Objects Overview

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