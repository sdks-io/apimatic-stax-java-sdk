# Item

Item/product catalog management

```java
ItemApi itemApi = client.getItemApi();
```

## Class Name

`ItemApi`

## Methods

* [Get Items](../../doc/controllers/item.md#get-items)
* [Post Item](../../doc/controllers/item.md#post-item)
* [Get Item Codes](../../doc/controllers/item.md#get-item-codes)
* [Get Item Categories](../../doc/controllers/item.md#get-item-categories)
* [Put Publish Bulk](../../doc/controllers/item.md#put-publish-bulk)
* [Put Unpublish Bulk](../../doc/controllers/item.md#put-unpublish-bulk)
* [Delete Item Bulk](../../doc/controllers/item.md#delete-item-bulk)
* [Get Item](../../doc/controllers/item.md#get-item)
* [Put Item](../../doc/controllers/item.md#put-item)
* [Delete Item](../../doc/controllers/item.md#delete-item)
* [Post Item Thumbnail](../../doc/controllers/item.md#post-item-thumbnail)
* [Put Item Increment](../../doc/controllers/item.md#put-item-increment)
* [Put Item Decrement](../../doc/controllers/item.md#put-item-decrement)


# Get Items

```java
CompletableFuture<ApiResponse<Void>> getItemsAsync(
    final Integer page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | `Integer` | Query, Optional | Page number for pagination |
| `perPage` | `Integer` | Query, Optional | Number of items per page |

## Response Type

`void`

## Example Usage

```java
Integer page = 1;
Integer perPage = 10;

itemApi.getItemsAsync(page, perPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post Item

```java
CompletableFuture<ApiResponse<Void>> postItemAsync(
    final Object body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `Object` | Body, Required | - |

## Response Type

`void`

## Example Usage

```java
Object body = ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}");

itemApi.postItemAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Item Codes

```java
CompletableFuture<ApiResponse<Void>> getItemCodesAsync()
```

## Response Type

`void`

## Example Usage

```java
itemApi.getItemCodesAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Item Categories

```java
CompletableFuture<ApiResponse<Void>> getItemCategoriesAsync()
```

## Response Type

`void`

## Example Usage

```java
itemApi.getItemCategoriesAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Publish Bulk

```java
CompletableFuture<ApiResponse<Void>> putPublishBulkAsync(
    final PutPublishBulkRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PutPublishBulkRequestBodyJson`](../../doc/models/put-publish-bulk-request-body-json.md) | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
PutPublishBulkRequestBodyJson body = new PutPublishBulkRequestBodyJson.Builder()
    .ids(Arrays.asList(
        UUID.fromString("57c6352a-aabf-4ead-9f60-cf7df39abdc9")
    ))
    .build();

itemApi.putPublishBulkAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Unpublish Bulk

```java
CompletableFuture<ApiResponse<Void>> putUnpublishBulkAsync(
    final PutUnpublishBulkRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PutUnpublishBulkRequestBodyJson`](../../doc/models/put-unpublish-bulk-request-body-json.md) | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
PutUnpublishBulkRequestBodyJson body = new PutUnpublishBulkRequestBodyJson.Builder()
    .ids(Arrays.asList(
        UUID.fromString("c6a05049-44fc-46ee-86ca-bb354bca4f45")
    ))
    .build();

itemApi.putUnpublishBulkAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Item Bulk

```java
CompletableFuture<ApiResponse<Void>> deleteItemBulkAsync(
    final DeleteItemBulkRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`DeleteItemBulkRequestBodyJson`](../../doc/models/delete-item-bulk-request-body-json.md) | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
DeleteItemBulkRequestBodyJson body = new DeleteItemBulkRequestBodyJson.Builder()
    .ids(Arrays.asList(
        UUID.fromString("1d75b6bb-9353-4237-89b1-4a1e1a93b40a")
    ))
    .build();

itemApi.deleteItemBulkAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Item

```java
CompletableFuture<ApiResponse<Void>> getItemAsync(
    final UUID id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID` | Template, Required | - |

## Response Type

`void`

## Example Usage

```java
UUID id = UUID.fromString("a81f05d3-2300-4479-af58-7c8f05fca455");

itemApi.getItemAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Item

```java
CompletableFuture<ApiResponse<Void>> putItemAsync(
    final UUID id,
    final Object body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID` | Template, Required | - |
| `body` | `Object` | Body, Required | - |

## Response Type

`void`

## Example Usage

```java
UUID id = UUID.fromString("b354c5c3-2419-4765-b26e-fb96b9d45232");
Object body = ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}");

itemApi.putItemAsync(id, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Item

```java
CompletableFuture<ApiResponse<Void>> deleteItemAsync(
    final UUID id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID` | Template, Required | - |

## Response Type

`void`

## Example Usage

```java
UUID id = UUID.fromString("c55080d9-f2dd-4ccf-b48a-04c1ef52b877");

itemApi.deleteItemAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post Item Thumbnail

```java
CompletableFuture<ApiResponse<Void>> postItemThumbnailAsync(
    final UUID id,
    final FileWrapper file)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID` | Template, Required | - |
| `file` | `FileWrapper` | Form, Optional | - |

## Response Type

`void`

## Example Usage

```java
UUID id = UUID.fromString("d0cdc89e-8e50-4234-a04d-6ca438ca9611");

itemApi.postItemThumbnailAsync(id, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Item Increment

```java
CompletableFuture<ApiResponse<Void>> putItemIncrementAsync(
    final UUID id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID` | Template, Required | - |

## Response Type

`void`

## Example Usage

```java
UUID id = UUID.fromString("e63c2153-0e5d-45fa-8b4e-0c4bce5361b8");

itemApi.putItemIncrementAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Item Decrement

```java
CompletableFuture<ApiResponse<Void>> putItemDecrementAsync(
    final UUID id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID` | Template, Required | - |

## Response Type

`void`

## Example Usage

```java
UUID id = UUID.fromString("985a2b2a-9f48-4a0c-b0d7-ba0cfad70faf");

itemApi.putItemDecrementAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

