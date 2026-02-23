# Invoice

Invoice management

```java
InvoiceApi invoiceApi = client.getInvoiceApi();
```

## Class Name

`InvoiceApi`

## Methods

* [Get Invoices](../../doc/controllers/invoice.md#get-invoices)
* [Post Invoice](../../doc/controllers/invoice.md#post-invoice)
* [Get Invoice](../../doc/controllers/invoice.md#get-invoice)
* [Put Invoice](../../doc/controllers/invoice.md#put-invoice)
* [Delete Invoice](../../doc/controllers/invoice.md#delete-invoice)
* [Put Send Invoice](../../doc/controllers/invoice.md#put-send-invoice)
* [Put Send Invoice Bulk](../../doc/controllers/invoice.md#put-send-invoice-bulk)
* [Put Test Attachment](../../doc/controllers/invoice.md#put-test-attachment)
* [Post Send Later](../../doc/controllers/invoice.md#post-send-later)
* [Post Invoice Payment](../../doc/controllers/invoice.md#post-invoice-payment)
* [Post Invoice Manual Payment](../../doc/controllers/invoice.md#post-invoice-manual-payment)


# Get Invoices

```java
CompletableFuture<ApiResponse<Object>> getInvoicesAsync(
    final Integer page,
    final Integer perPage)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | `Integer` | Query, Optional | Page number for pagination |
| `perPage` | `Integer` | Query, Optional | Number of items per page |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type `Object`.

## Example Usage

```java
Integer page = 1;
Integer perPage = 10;

invoiceApi.getInvoicesAsync(page, perPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post Invoice

```java
CompletableFuture<ApiResponse<Object>> postInvoiceAsync(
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

invoiceApi.postInvoiceAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Invoice

```java
CompletableFuture<ApiResponse<Object>> getInvoiceAsync(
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
UUID id = UUID.fromString("81151595-7c10-4299-be43-7704793ef793");

invoiceApi.getInvoiceAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Invoice

```java
CompletableFuture<ApiResponse<Void>> putInvoiceAsync(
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
UUID id = UUID.fromString("c9a88204-db77-49b2-8c2c-f889023c6f8d");
Object body = ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}");

invoiceApi.putInvoiceAsync(id, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Invoice

```java
CompletableFuture<ApiResponse<Void>> deleteInvoiceAsync(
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
UUID id = UUID.fromString("40e95c07-2473-4600-ad82-f3b3b8cd53a7");

invoiceApi.deleteInvoiceAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Send Invoice

```java
CompletableFuture<ApiResponse<Void>> putSendInvoiceAsync(
    final UUID id,
    final PutSendInvoiceMethod method)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID` | Template, Required | - |
| `method` | [`PutSendInvoiceMethod`](../../doc/models/put-send-invoice-method.md) | Template, Required | - |

## Response Type

`void`

## Example Usage

```java
UUID id = UUID.fromString("3986a8a3-de88-4639-a4df-b23909a8328e");
PutSendInvoiceMethod method = PutSendInvoiceMethod.EMAIL;

invoiceApi.putSendInvoiceAsync(id, method).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Send Invoice Bulk

```java
CompletableFuture<ApiResponse<Void>> putSendInvoiceBulkAsync(
    final PutSendInvoiceBulkMethod method,
    final PutSendInvoiceBulkRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `method` | [`PutSendInvoiceBulkMethod`](../../doc/models/put-send-invoice-bulk-method.md) | Template, Required | - |
| `body` | [`PutSendInvoiceBulkRequestBodyJson`](../../doc/models/put-send-invoice-bulk-request-body-json.md) | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
PutSendInvoiceBulkMethod method = PutSendInvoiceBulkMethod.EMAIL;
PutSendInvoiceBulkRequestBodyJson body = new PutSendInvoiceBulkRequestBodyJson.Builder()
    .invoiceIds(Arrays.asList(
        UUID.fromString("b2306869-442a-421c-8b1e-87e1077724fe")
    ))
    .build();

invoiceApi.putSendInvoiceBulkAsync(method, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Test Attachment

```java
CompletableFuture<ApiResponse<Void>> putTestAttachmentAsync(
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
UUID id = UUID.fromString("40b10596-acc0-4112-a792-6ee66a974760");

invoiceApi.putTestAttachmentAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post Send Later

```java
CompletableFuture<ApiResponse<Void>> postSendLaterAsync(
    final UUID id,
    final PostSendLaterMethod method,
    final PostSendLaterRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID` | Template, Required | - |
| `method` | [`PostSendLaterMethod`](../../doc/models/post-send-later-method.md) | Template, Required | - |
| `body` | [`PostSendLaterRequestBodyJson`](../../doc/models/post-send-later-request-body-json.md) | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
UUID id = UUID.fromString("8c4fc874-5b49-48f1-b281-9a32d6c6fe1f");
PostSendLaterMethod method = PostSendLaterMethod.EMAIL;
PostSendLaterRequestBodyJson body = new PostSendLaterRequestBodyJson.Builder()
    .sendAt(DateTimeHelper.fromRfc8601DateTime("2026-02-19T11:30:08.0367268Z"))
    .build();

invoiceApi.postSendLaterAsync(id, method, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post Invoice Payment

```java
CompletableFuture<ApiResponse<Void>> postInvoicePaymentAsync(
    final UUID id,
    final PostInvoicePaymentRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID` | Template, Required | - |
| `body` | [`PostInvoicePaymentRequestBodyJson`](../../doc/models/post-invoice-payment-request-body-json.md) | Body, Required | - |

## Response Type

`void`

## Example Usage

```java
UUID id = UUID.fromString("d2bd0f69-cfbc-46b4-b6ca-7437a6b397aa");
PostInvoicePaymentRequestBodyJson body = new PostInvoicePaymentRequestBodyJson.Builder()
    .paymentMethodId(UUID.fromString("00aa237f-4511-4727-b657-6f13f8497a82"))
    .applyBalance(true)
    .build();

invoiceApi.postInvoicePaymentAsync(id, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post Invoice Manual Payment

```java
CompletableFuture<ApiResponse<Void>> postInvoiceManualPaymentAsync(
    final UUID id,
    final PostInvoiceManualPaymentMethod method,
    final PostInvoiceManualPaymentRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID` | Template, Required | - |
| `method` | [`PostInvoiceManualPaymentMethod`](../../doc/models/post-invoice-manual-payment-method.md) | Template, Required | - |
| `body` | [`PostInvoiceManualPaymentRequestBodyJson`](../../doc/models/post-invoice-manual-payment-request-body-json.md) | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
UUID id = UUID.fromString("2ece5d32-0d05-473b-b017-8ab6354a7515");
PostInvoiceManualPaymentMethod method = PostInvoiceManualPaymentMethod.CASH;
PostInvoiceManualPaymentRequestBodyJson body = new PostInvoiceManualPaymentRequestBodyJson.Builder()
    .total(50D)
    .build();

invoiceApi.postInvoiceManualPaymentAsync(id, method, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

