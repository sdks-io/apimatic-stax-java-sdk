# Webhook

Webhook management

```java
WebhookApi webhookApi = client.getWebhookApi();
```

## Class Name

`WebhookApi`

## Methods

* [Get Webhooks](../../doc/controllers/webhook.md#get-webhooks)
* [Post Webhook](../../doc/controllers/webhook.md#post-webhook)
* [Get Webhook List](../../doc/controllers/webhook.md#get-webhook-list)
* [Get Webhook](../../doc/controllers/webhook.md#get-webhook)
* [Delete Webhook](../../doc/controllers/webhook.md#delete-webhook)


# Get Webhooks

```java
CompletableFuture<ApiResponse<List<Object>>> getWebhooksAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type `List<Object>`.

## Example Usage

```java
webhookApi.getWebhooksAsync().thenAccept(result -> {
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


# Post Webhook

```java
CompletableFuture<ApiResponse<Object>> postWebhookAsync(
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

webhookApi.postWebhookAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Webhook List

```java
CompletableFuture<ApiResponse<Void>> getWebhookListAsync()
```

## Response Type

`void`

## Example Usage

```java
webhookApi.getWebhookListAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Webhook

```java
CompletableFuture<ApiResponse<Object>> getWebhookAsync(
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
UUID id = UUID.fromString("3a301e36-8577-4eb9-bb91-e3b31701f469");

webhookApi.getWebhookAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Webhook

```java
CompletableFuture<ApiResponse<Void>> deleteWebhookAsync(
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
UUID id = UUID.fromString("ed84dd28-fc07-4a37-860d-0e4adf63d16d");

webhookApi.deleteWebhookAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

