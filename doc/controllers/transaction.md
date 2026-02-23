# Transaction

Transaction processing and management

```java
TransactionApi transactionApi = client.getTransactionApi();
```

## Class Name

`TransactionApi`

## Methods

* [Get Transactions](../../doc/controllers/transaction.md#get-transactions)
* [Post Transaction](../../doc/controllers/transaction.md#post-transaction)
* [Get Transaction](../../doc/controllers/transaction.md#get-transaction)
* [Put Transaction](../../doc/controllers/transaction.md#put-transaction)
* [Post Refund](../../doc/controllers/transaction.md#post-refund)
* [Post Void](../../doc/controllers/transaction.md#post-void)
* [Post Void or Refund](../../doc/controllers/transaction.md#post-void-or-refund)
* [Post Capture](../../doc/controllers/transaction.md#post-capture)
* [Get Related Transaction](../../doc/controllers/transaction.md#get-related-transaction)
* [Put Receipt](../../doc/controllers/transaction.md#put-receipt)
* [Post Receipt](../../doc/controllers/transaction.md#post-receipt)
* [Put Email Receipt](../../doc/controllers/transaction.md#put-email-receipt)
* [Post Email Receipt](../../doc/controllers/transaction.md#post-email-receipt)
* [Put Sms Receipt](../../doc/controllers/transaction.md#put-sms-receipt)
* [Post Sms Receipt](../../doc/controllers/transaction.md#post-sms-receipt)
* [Put Receipt Bulk Method](../../doc/controllers/transaction.md#put-receipt-bulk-method)
* [Put Receipt Bulk](../../doc/controllers/transaction.md#put-receipt-bulk)
* [Post Transaction Log](../../doc/controllers/transaction.md#post-transaction-log)
* [Get Transaction Funding](../../doc/controllers/transaction.md#get-transaction-funding)


# Get Transactions

```java
CompletableFuture<ApiResponse<Object>> getTransactionsAsync(
    final Integer page,
    final Integer perPage,
    final String keywords,
    final LocalDate startDate,
    final LocalDate endDate,
    final String type,
    final Boolean success)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | `Integer` | Query, Optional | Page number for pagination |
| `perPage` | `Integer` | Query, Optional | Number of items per page |
| `keywords` | `String` | Query, Optional | - |
| `startDate` | `LocalDate` | Query, Optional | - |
| `endDate` | `LocalDate` | Query, Optional | - |
| `type` | `String` | Query, Optional | - |
| `success` | `Boolean` | Query, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type `Object`.

## Example Usage

```java
Integer page = 1;
Integer perPage = 10;
String keywords = "string";
LocalDate startDate = DateTimeHelper.fromSimpleDate("2026-02-19");
LocalDate endDate = DateTimeHelper.fromSimpleDate("2026-02-19");
String type = "string";
Boolean success = true;

transactionApi.getTransactionsAsync(page, perPage, keywords, startDate, endDate, type, success).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post Transaction

```java
CompletableFuture<ApiResponse<Object>> postTransactionAsync(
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

transactionApi.postTransactionAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Transaction

```java
CompletableFuture<ApiResponse<Object>> getTransactionAsync(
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
UUID id = UUID.fromString("9e5a6f9d-ae83-4f4b-b89e-e376a3b7d966");

transactionApi.getTransactionAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Transaction

```java
CompletableFuture<ApiResponse<Void>> putTransactionAsync(
    final UUID id,
    final PutTransactionRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID` | Template, Required | - |
| `body` | [`PutTransactionRequestBodyJson`](../../doc/models/put-transaction-request-body-json.md) | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
UUID id = UUID.fromString("b7dc6b43-45f8-4075-a4f0-5f53a7673526");
PutTransactionRequestBodyJson body = new PutTransactionRequestBodyJson.Builder()
    .meta(ApiHelper.deserialize("{}"))
    .build();

transactionApi.putTransactionAsync(id, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post Refund

```java
CompletableFuture<ApiResponse<Object>> postRefundAsync(
    final UUID id,
    final PostRefundRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID` | Template, Required | - |
| `body` | [`PostRefundRequestBodyJson`](../../doc/models/post-refund-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type `Object`.

## Example Usage

```java
UUID id = UUID.fromString("d5be49c9-1035-4718-8ea9-ae8642f12638");
PostRefundRequestBodyJson body = new PostRefundRequestBodyJson.Builder()
    .total(50D)
    .build();

transactionApi.postRefundAsync(id, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post Void

```java
CompletableFuture<ApiResponse<Object>> postVoidAsync(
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
UUID id = UUID.fromString("fb65aad6-0d2e-4f5e-b269-3eddc2fc7065");

transactionApi.postVoidAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post Void or Refund

```java
CompletableFuture<ApiResponse<Void>> postVoidOrRefundAsync(
    final UUID id,
    final PostVoidOrRefundRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID` | Template, Required | - |
| `body` | [`PostVoidOrRefundRequestBodyJson`](../../doc/models/post-void-or-refund-request-body-json.md) | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
UUID id = UUID.fromString("3e9afa46-6e98-4ceb-afee-b5d5ceb66c02");
PostVoidOrRefundRequestBodyJson body = new PostVoidOrRefundRequestBodyJson.Builder()
    .total(50D)
    .build();

transactionApi.postVoidOrRefundAsync(id, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post Capture

```java
CompletableFuture<ApiResponse<Void>> postCaptureAsync(
    final UUID id,
    final PostCaptureRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID` | Template, Required | - |
| `body` | [`PostCaptureRequestBodyJson`](../../doc/models/post-capture-request-body-json.md) | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
UUID id = UUID.fromString("106a3f6a-91e5-4f04-bb62-62b545983b93");
PostCaptureRequestBodyJson body = new PostCaptureRequestBodyJson.Builder()
    .total(50D)
    .build();

transactionApi.postCaptureAsync(id, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Related Transaction

```java
CompletableFuture<ApiResponse<Void>> getRelatedTransactionAsync(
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
UUID id = UUID.fromString("c00ffecd-a725-445a-aa69-22ae42567f00");

transactionApi.getRelatedTransactionAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Receipt

```java
CompletableFuture<ApiResponse<Void>> putReceiptAsync(
    final UUID id,
    final PutReceiptMethod method,
    final PutReceiptRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID` | Template, Required | - |
| `method` | [`PutReceiptMethod`](../../doc/models/put-receipt-method.md) | Template, Required | - |
| `body` | [`PutReceiptRequestBodyJson`](../../doc/models/put-receipt-request-body-json.md) | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
UUID id = UUID.fromString("a5dfe5e0-325f-4ada-8f3f-0e43d8008bb5");
PutReceiptMethod method = PutReceiptMethod.EMAIL;
PutReceiptRequestBodyJson body = new PutReceiptRequestBodyJson.Builder()
    .email("user@example.com")
    .phone("string")
    .build();

transactionApi.putReceiptAsync(id, method, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post Receipt

```java
CompletableFuture<ApiResponse<Void>> postReceiptAsync(
    final UUID id,
    final PostReceiptMethod method,
    final Object body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID` | Template, Required | - |
| `method` | [`PostReceiptMethod`](../../doc/models/post-receipt-method.md) | Template, Required | - |
| `body` | `Object` | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
UUID id = UUID.fromString("23a84d63-5733-4e9e-b078-1a3e15c155f0");
PostReceiptMethod method = PostReceiptMethod.EMAIL;

transactionApi.postReceiptAsync(id, method, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Email Receipt

```java
CompletableFuture<ApiResponse<Void>> putEmailReceiptAsync(
    final UUID id,
    final PutEmailReceiptRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID` | Template, Required | - |
| `body` | [`PutEmailReceiptRequestBodyJson`](../../doc/models/put-email-receipt-request-body-json.md) | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
UUID id = UUID.fromString("0c573f40-814a-49c1-973a-0998b4d49fdd");
PutEmailReceiptRequestBodyJson body = new PutEmailReceiptRequestBodyJson.Builder()
    .email("user@example.com")
    .build();

transactionApi.putEmailReceiptAsync(id, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post Email Receipt

```java
CompletableFuture<ApiResponse<Void>> postEmailReceiptAsync(
    final UUID id,
    final PostEmailReceiptRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID` | Template, Required | - |
| `body` | [`PostEmailReceiptRequestBodyJson`](../../doc/models/post-email-receipt-request-body-json.md) | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
UUID id = UUID.fromString("ea1ecfc6-2cc5-41c2-a7e4-885d894aa241");
PostEmailReceiptRequestBodyJson body = new PostEmailReceiptRequestBodyJson.Builder()
    .email("user@example.com")
    .build();

transactionApi.postEmailReceiptAsync(id, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Sms Receipt

```java
CompletableFuture<ApiResponse<Void>> putSmsReceiptAsync(
    final UUID id,
    final PutSmsReceiptRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID` | Template, Required | - |
| `body` | [`PutSmsReceiptRequestBodyJson`](../../doc/models/put-sms-receipt-request-body-json.md) | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
UUID id = UUID.fromString("b0e7e7cd-c3bc-468e-a52d-553205fe6266");
PutSmsReceiptRequestBodyJson body = new PutSmsReceiptRequestBodyJson.Builder()
    .phone("string")
    .build();

transactionApi.putSmsReceiptAsync(id, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post Sms Receipt

```java
CompletableFuture<ApiResponse<Void>> postSmsReceiptAsync(
    final UUID id,
    final PostSmsReceiptRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID` | Template, Required | - |
| `body` | [`PostSmsReceiptRequestBodyJson`](../../doc/models/post-sms-receipt-request-body-json.md) | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
UUID id = UUID.fromString("11694b8e-b5d5-473c-b91d-914f5806bf49");
PostSmsReceiptRequestBodyJson body = new PostSmsReceiptRequestBodyJson.Builder()
    .phone("string")
    .build();

transactionApi.postSmsReceiptAsync(id, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Receipt Bulk Method

```java
CompletableFuture<ApiResponse<Void>> putReceiptBulkMethodAsync(
    final PutReceiptBulkMethodMethod method,
    final PutReceiptBulkMethodRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `method` | [`PutReceiptBulkMethodMethod`](../../doc/models/put-receipt-bulk-method-method.md) | Template, Required | - |
| `body` | [`PutReceiptBulkMethodRequestBodyJson`](../../doc/models/put-receipt-bulk-method-request-body-json.md) | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
PutReceiptBulkMethodMethod method = PutReceiptBulkMethodMethod.EMAIL;
PutReceiptBulkMethodRequestBodyJson body = new PutReceiptBulkMethodRequestBodyJson.Builder()
    .transactionIds(Arrays.asList(
        UUID.fromString("c29dcf19-ff14-4e95-840e-aa9ff5c44854")
    ))
    .build();

transactionApi.putReceiptBulkMethodAsync(method, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Receipt Bulk

```java
CompletableFuture<ApiResponse<Void>> putReceiptBulkAsync(
    final PutReceiptBulkRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PutReceiptBulkRequestBodyJson`](../../doc/models/put-receipt-bulk-request-body-json.md) | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
PutReceiptBulkRequestBodyJson body = new PutReceiptBulkRequestBodyJson.Builder()
    .transactionIds(Arrays.asList(
        UUID.fromString("f1dc205a-b708-421b-8fb7-db227a386486")
    ))
    .build();

transactionApi.putReceiptBulkAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post Transaction Log

```java
CompletableFuture<ApiResponse<Void>> postTransactionLogAsync(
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
transactionApi.postTransactionLogAsync(null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Transaction Funding

```java
CompletableFuture<ApiResponse<Void>> getTransactionFundingAsync(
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
UUID id = UUID.fromString("97a483e2-c46f-44a6-8049-000ef8da33ee");

transactionApi.getTransactionFundingAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

