# Team

Team/merchant management

```java
TeamApi teamApi = client.getTeamApi();
```

## Class Name

`TeamApi`

## Methods

* [Get Team](../../doc/controllers/team.md#get-team)
* [Post Merchant](../../doc/controllers/team.md#post-merchant)
* [Put Merchant](../../doc/controllers/team.md#put-merchant)
* [Get Team Gateways](../../doc/controllers/team.md#get-team-gateways)
* [Get Mobile Reader Info](../../doc/controllers/team.md#get-mobile-reader-info)
* [Clone Merchant Team](../../doc/controllers/team.md#clone-merchant-team)
* [Put Notify Email](../../doc/controllers/team.md#put-notify-email)


# Get Team

```java
CompletableFuture<ApiResponse<Object>> getTeamAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type `Object`.

## Example Usage

```java
teamApi.getTeamAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post Merchant

```java
CompletableFuture<ApiResponse<Object>> postMerchantAsync(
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

teamApi.postMerchantAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Merchant

```java
CompletableFuture<ApiResponse<Object>> putMerchantAsync(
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

teamApi.putMerchantAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Team Gateways

```java
CompletableFuture<ApiResponse<List<Object>>> getTeamGatewaysAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type `List<Object>`.

## Example Usage

```java
teamApi.getTeamGatewaysAsync().thenAccept(result -> {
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


# Get Mobile Reader Info

```java
CompletableFuture<ApiResponse<Void>> getMobileReaderInfoAsync()
```

## Response Type

`void`

## Example Usage

```java
teamApi.getMobileReaderInfoAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Clone Merchant Team

```java
CompletableFuture<ApiResponse<Void>> cloneMerchantTeamAsync(
    final UUID merchantId,
    final Object body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `UUID` | Template, Required | - |
| `body` | `Object` | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
UUID merchantId = UUID.fromString("c037467a-154e-4398-adb3-08b3a1d7fc24");

teamApi.cloneMerchantTeamAsync(merchantId, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Notify Email

```java
CompletableFuture<ApiResponse<Void>> putNotifyEmailAsync(
    final String notificationType,
    final PutNotifyEmailRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `notificationType` | `String` | Template, Required | - |
| `body` | [`PutNotifyEmailRequestBodyJson`](../../doc/models/put-notify-email-request-body-json.md) | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
String notificationType = "string";
PutNotifyEmailRequestBodyJson body = new PutNotifyEmailRequestBodyJson.Builder()
    .email("user@example.com")
    .build();

teamApi.putNotifyEmailAsync(notificationType, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

