# Verify

Card verification

```java
VerifyApi verifyApi = client.getVerifyApi();
```

## Class Name

`VerifyApi`

## Methods

* [Get Verifications](../../doc/controllers/verify.md#get-verifications)
* [Post Verification](../../doc/controllers/verify.md#post-verification)


# Get Verifications

```java
CompletableFuture<ApiResponse<Void>> getVerificationsAsync()
```

## Response Type

`void`

## Example Usage

```java
verifyApi.getVerificationsAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post Verification

```java
CompletableFuture<ApiResponse<Void>> postVerificationAsync(
    final PostVerificationRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PostVerificationRequestBodyJson`](../../doc/models/post-verification-request-body-json.md) | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
PostVerificationRequestBodyJson body = new PostVerificationRequestBodyJson.Builder()
    .paymentMethodId(UUID.fromString("3a64f5ce-e2f7-4809-991e-45ac6e95e0ab"))
    .build();

verifyApi.postVerificationAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

