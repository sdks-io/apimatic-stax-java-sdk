# Web Payment

```java
WebPaymentApi webPaymentApi = client.getWebPaymentApi();
```

## Class Name

`WebPaymentApi`


# Post Web Payment Transaction

```java
CompletableFuture<ApiResponse<Void>> postWebPaymentTransactionAsync(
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

webPaymentApi.postWebPaymentTransactionAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

