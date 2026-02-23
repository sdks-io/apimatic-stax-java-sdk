# Hello Sign

HelloSign e-signature integration

```java
HelloSignApi helloSignApi = client.getHelloSignApi();
```

## Class Name

`HelloSignApi`

## Methods

* [Post Hello Sign Send Email](../../doc/controllers/hello-sign.md#post-hello-sign-send-email)
* [Get Hello Sign Templates](../../doc/controllers/hello-sign.md#get-hello-sign-templates)
* [Get Hello Sign Template](../../doc/controllers/hello-sign.md#get-hello-sign-template)
* [Post Hello Sign Signature Url](../../doc/controllers/hello-sign.md#post-hello-sign-signature-url)
* [Get Hello Sign Signatures](../../doc/controllers/hello-sign.md#get-hello-sign-signatures)


# Post Hello Sign Send Email

```java
CompletableFuture<ApiResponse<Void>> postHelloSignSendEmailAsync(
    final Object body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `Object` | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
helloSignApi.postHelloSignSendEmailAsync(null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Hello Sign Templates

```java
CompletableFuture<ApiResponse<Void>> getHelloSignTemplatesAsync()
```

## Response Type

`void`

## Example Usage

```java
helloSignApi.getHelloSignTemplatesAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Hello Sign Template

```java
CompletableFuture<ApiResponse<Void>> getHelloSignTemplateAsync(
    final String templateId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `templateId` | `String` | Template, Required | - |

## Response Type

`void`

## Example Usage

```java
String templateId = "string";

helloSignApi.getHelloSignTemplateAsync(templateId).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post Hello Sign Signature Url

```java
CompletableFuture<ApiResponse<Void>> postHelloSignSignatureUrlAsync(
    final String templateId,
    final Object body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `templateId` | `String` | Template, Required | - |
| `body` | `Object` | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
String templateId = "string";

helloSignApi.postHelloSignSignatureUrlAsync(templateId, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Hello Sign Signatures

```java
CompletableFuture<ApiResponse<Void>> getHelloSignSignaturesAsync(
    final UUID merchantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `UUID` | Template, Required | - |

## Response Type

`void`

## Example Usage

```java
UUID merchantId = UUID.fromString("27b43713-39b9-41d7-93cf-d5919bd75de9");

helloSignApi.getHelloSignSignaturesAsync(merchantId).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

