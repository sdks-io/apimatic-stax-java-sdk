# Self

Current authenticated user operations

```java
SelfApi selfApi = client.getSelfApi();
```

## Class Name

`SelfApi`

## Methods

* [Get Self Root](../../doc/controllers/self.md#get-self-root)
* [Get Self](../../doc/controllers/self.md#get-self)
* [Put Self User](../../doc/controllers/self.md#put-self-user)
* [Get Self List](../../doc/controllers/self.md#get-self-list)
* [Put Resend Email Verification](../../doc/controllers/self.md#put-resend-email-verification)
* [Put Acknowledgment](../../doc/controllers/self.md#put-acknowledgment)
* [Put Set Default Merchant](../../doc/controllers/self.md#put-set-default-merchant)
* [Put Self Merchant Option](../../doc/controllers/self.md#put-self-merchant-option)
* [Get Fee Statement Messages](../../doc/controllers/self.md#get-fee-statement-messages)
* [Get Saasquatch Token](../../doc/controllers/self.md#get-saasquatch-token)


# Get Self Root

```java
CompletableFuture<ApiResponse<Object>> getSelfRootAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type `Object`.

## Example Usage

```java
selfApi.getSelfRootAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized - Invalid or missing authentication token | `ApiException` |


# Get Self

```java
CompletableFuture<ApiResponse<Object>> getSelfAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type `Object`.

## Example Usage

```java
selfApi.getSelfAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized - Invalid or missing authentication token | `ApiException` |


# Put Self User

```java
CompletableFuture<ApiResponse<Object>> putSelfUserAsync(
    final Object body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `Object` | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type `Object`.

## Example Usage

```java
Object body = ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}");

selfApi.putSelfUserAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Self List

```java
CompletableFuture<ApiResponse<List<Object>>> getSelfListAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type `List<Object>`.

## Example Usage

```java
selfApi.getSelfListAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response

```
[
  null
]
```


# Put Resend Email Verification

```java
CompletableFuture<ApiResponse<Void>> putResendEmailVerificationAsync()
```

## Response Type

`void`

## Example Usage

```java
selfApi.putResendEmailVerificationAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Acknowledgment

```java
CompletableFuture<ApiResponse<Void>> putAcknowledgmentAsync(
    final String key)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `key` | `String` | Template, Required | - |

## Response Type

`void`

## Example Usage

```java
String key = "string";

selfApi.putAcknowledgmentAsync(key).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Set Default Merchant

```java
CompletableFuture<ApiResponse<Void>> putSetDefaultMerchantAsync(
    final PutSetDefaultMerchantRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PutSetDefaultMerchantRequestBodyJson`](../../doc/models/put-set-default-merchant-request-body-json.md) | Body, Required | - |

## Response Type

`void`

## Example Usage

```java
PutSetDefaultMerchantRequestBodyJson body = new PutSetDefaultMerchantRequestBodyJson.Builder()
    .merchantId(UUID.fromString("195b4ff0-2c81-45b0-b052-698ee00a5291"))
    .build();

selfApi.putSetDefaultMerchantAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Self Merchant Option

```java
CompletableFuture<ApiResponse<Void>> putSelfMerchantOptionAsync(
    final String option,
    final Object body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `option` | `String` | Template, Required | - |
| `body` | `Object` | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
String option = "string";

selfApi.putSelfMerchantOptionAsync(option, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Fee Statement Messages

```java
CompletableFuture<ApiResponse<List<Object>>> getFeeStatementMessagesAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type `List<Object>`.

## Example Usage

```java
selfApi.getFeeStatementMessagesAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

## Example Response

```
[
  null
]
```


# Get Saasquatch Token

```java
CompletableFuture<ApiResponse<Void>> getSaasquatchTokenAsync()
```

## Response Type

`void`

## Example Usage

```java
selfApi.getSaasquatchTokenAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

