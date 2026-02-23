# Credit

Credit operations

```java
CreditApi creditApi = client.getCreditApi();
```

## Class Name

`CreditApi`


# Post Credit

```java
CompletableFuture<ApiResponse<Void>> postCreditAsync(
    final PostCreditRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PostCreditRequestBodyJson`](../../doc/models/post-credit-request-body-json.md) | Body, Required | - |

## Response Type

`void`

## Example Usage

```java
PostCreditRequestBodyJson body = new PostCreditRequestBodyJson.Builder()
    .paymentMethodId(UUID.fromString("c00a2852-cac9-48b2-ac7f-7a22243caae6"))
    .total(50D)
    .meta(ApiHelper.deserialize("{}"))
    .build();

creditApi.postCreditAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

