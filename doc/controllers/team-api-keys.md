# Team API Keys

```java
TeamApiKeysApi teamApiKeysApi = client.getTeamApiKeysApi();
```

## Class Name

`TeamApiKeysApi`

## Methods

* [Get Ephemeral Token Root](../../doc/controllers/team-api-keys.md#get-ephemeral-token-root)
* [Get Team Api Keys](../../doc/controllers/team-api-keys.md#get-team-api-keys)
* [Post Team Api Key](../../doc/controllers/team-api-keys.md#post-team-api-key)
* [Get Ephemeral Token](../../doc/controllers/team-api-keys.md#get-ephemeral-token)
* [Get Team Api Key](../../doc/controllers/team-api-keys.md#get-team-api-key)
* [Put Team Api Key](../../doc/controllers/team-api-keys.md#put-team-api-key)
* [Delete Team Api Key](../../doc/controllers/team-api-keys.md#delete-team-api-key)


# Get Ephemeral Token Root

```java
CompletableFuture<ApiResponse<GetEphemeralTokenRootResponse200Json>> getEphemeralTokenRootAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`GetEphemeralTokenRootResponse200Json`](../../doc/models/get-ephemeral-token-root-response-200-json.md).

## Example Usage

```java
teamApiKeysApi.getEphemeralTokenRootAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Team Api Keys

```java
CompletableFuture<ApiResponse<List<Object>>> getTeamApiKeysAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type `List<Object>`.

## Example Usage

```java
teamApiKeysApi.getTeamApiKeysAsync().thenAccept(result -> {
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


# Post Team Api Key

```java
CompletableFuture<ApiResponse<Object>> postTeamApiKeyAsync(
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

teamApiKeysApi.postTeamApiKeyAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Ephemeral Token

```java
CompletableFuture<ApiResponse<GetEphemeralTokenResponse200Json>> getEphemeralTokenAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type [`GetEphemeralTokenResponse200Json`](../../doc/models/get-ephemeral-token-response-200-json.md).

## Example Usage

```java
teamApiKeysApi.getEphemeralTokenAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Team Api Key

```java
CompletableFuture<ApiResponse<Object>> getTeamApiKeyAsync(
    final UUID id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type `Object`.

## Example Usage

```java
UUID id = UUID.fromString("9d376b36-5830-4223-a19b-63332e894b5b");

teamApiKeysApi.getTeamApiKeyAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Team Api Key

```java
CompletableFuture<ApiResponse<Void>> putTeamApiKeyAsync(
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
UUID id = UUID.fromString("582f3004-6e54-4af8-b3ed-dfd3a7d5cb2a");
Object body = ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}");

teamApiKeysApi.putTeamApiKeyAsync(id, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Team Api Key

```java
CompletableFuture<ApiResponse<Void>> deleteTeamApiKeyAsync(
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
UUID id = UUID.fromString("9ab156f0-7b75-47f5-85fc-0800e7eaefb3");

teamApiKeysApi.deleteTeamApiKeyAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

