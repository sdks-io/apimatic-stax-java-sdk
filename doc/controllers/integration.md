# Integration

Third-party integration management

```java
IntegrationApi integrationApi = client.getIntegrationApi();
```

## Class Name

`IntegrationApi`

## Methods

* [Get Integrations](../../doc/controllers/integration.md#get-integrations)
* [Get Integration](../../doc/controllers/integration.md#get-integration)
* [Put Verify Integration Token](../../doc/controllers/integration.md#put-verify-integration-token)
* [Delete Integration](../../doc/controllers/integration.md#delete-integration)
* [Post Integration Action](../../doc/controllers/integration.md#post-integration-action)


# Get Integrations

```java
CompletableFuture<ApiResponse<Void>> getIntegrationsAsync()
```

## Response Type

`void`

## Example Usage

```java
integrationApi.getIntegrationsAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Integration

```java
CompletableFuture<ApiResponse<Void>> getIntegrationAsync(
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
UUID id = UUID.fromString("41c344b6-bc2e-4092-a678-a1a8409a5c3d");

integrationApi.getIntegrationAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Verify Integration Token

```java
CompletableFuture<ApiResponse<Void>> putVerifyIntegrationTokenAsync(
    final UUID id,
    final PutVerifyIntegrationTokenRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID` | Template, Required | - |
| `body` | [`PutVerifyIntegrationTokenRequestBodyJson`](../../doc/models/put-verify-integration-token-request-body-json.md) | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
UUID id = UUID.fromString("1d629d0a-761e-47be-9c95-b3b05359a005");
PutVerifyIntegrationTokenRequestBodyJson body = new PutVerifyIntegrationTokenRequestBodyJson.Builder()
    .token("string")
    .build();

integrationApi.putVerifyIntegrationTokenAsync(id, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Integration

```java
CompletableFuture<ApiResponse<Void>> deleteIntegrationAsync(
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
UUID id = UUID.fromString("c5037cf1-72f1-43e3-8760-2b3d9eca01d9");

integrationApi.deleteIntegrationAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post Integration Action

```java
CompletableFuture<ApiResponse<Void>> postIntegrationActionAsync(
    final UUID id,
    final String action,
    final Object body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID` | Template, Required | - |
| `action` | `String` | Template, Required | - |
| `body` | `Object` | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
UUID id = UUID.fromString("fc3ca542-6b3b-41df-8926-c69ebb1332bb");
String action = "string";

integrationApi.postIntegrationActionAsync(id, action, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

