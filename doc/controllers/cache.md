# Cache

```java
CacheApi cacheApi = client.getCacheApi();
```

## Class Name

`CacheApi`


# Post Cache Test

```java
CompletableFuture<ApiResponse<Void>> postCacheTestAsync(
    final PostCacheTestRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PostCacheTestRequestBodyJson`](../../doc/models/post-cache-test-request-body-json.md) | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
PostCacheTestRequestBodyJson body = new PostCacheTestRequestBodyJson.Builder()
    .key("string")
    .build();

cacheApi.postCacheTestAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

