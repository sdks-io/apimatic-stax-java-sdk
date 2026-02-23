# Terminal

Terminal signature operations

```java
TerminalApi terminalApi = client.getTerminalApi();
```

## Class Name

`TerminalApi`

## Methods

* [Post Terminal Signature](../../doc/controllers/terminal.md#post-terminal-signature)
* [Get Terminal Signature](../../doc/controllers/terminal.md#get-terminal-signature)
* [Put Terminal Signature](../../doc/controllers/terminal.md#put-terminal-signature)


# Post Terminal Signature

```java
CompletableFuture<ApiResponse<Void>> postTerminalSignatureAsync(
    final PostTerminalSignatureRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PostTerminalSignatureRequestBodyJson`](../../doc/models/post-terminal-signature-request-body-json.md) | Body, Required | - |

## Response Type

`void`

## Example Usage

```java
PostTerminalSignatureRequestBodyJson body = new PostTerminalSignatureRequestBodyJson.Builder()
    .signature("string")
    .transactionId(UUID.fromString("2b27b12d-62c9-4de8-837c-b2d3152f887b"))
    .build();

terminalApi.postTerminalSignatureAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Terminal Signature

```java
CompletableFuture<ApiResponse<Void>> getTerminalSignatureAsync(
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
UUID id = UUID.fromString("fb540612-06e6-42d6-ad42-ace30430040e");

terminalApi.getTerminalSignatureAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Terminal Signature

```java
CompletableFuture<ApiResponse<Void>> putTerminalSignatureAsync(
    final UUID id,
    final PutTerminalSignatureRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID` | Template, Required | - |
| `body` | [`PutTerminalSignatureRequestBodyJson`](../../doc/models/put-terminal-signature-request-body-json.md) | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
UUID id = UUID.fromString("e185fda8-bda6-444c-8345-b9916317daed");
PutTerminalSignatureRequestBodyJson body = new PutTerminalSignatureRequestBodyJson.Builder()
    .signature("string")
    .build();

terminalApi.putTerminalSignatureAsync(id, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

