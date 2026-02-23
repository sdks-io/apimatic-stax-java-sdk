# Customer

Customer management

```java
CustomerApi customerApi = client.getCustomerApi();
```

## Class Name

`CustomerApi`

## Methods

* [Get Customers](../../doc/controllers/customer.md#get-customers)
* [Post Customer](../../doc/controllers/customer.md#post-customer)
* [Delete Customer Bulk](../../doc/controllers/customer.md#delete-customer-bulk)
* [Put Restore Customer Bulk](../../doc/controllers/customer.md#put-restore-customer-bulk)
* [Post Find or Create Customer](../../doc/controllers/customer.md#post-find-or-create-customer)
* [Get Customer](../../doc/controllers/customer.md#get-customer)
* [Put Customer](../../doc/controllers/customer.md#put-customer)
* [Delete Customer](../../doc/controllers/customer.md#delete-customer)
* [Put Restore Customer](../../doc/controllers/customer.md#put-restore-customer)
* [Get Customer Files](../../doc/controllers/customer.md#get-customer-files)
* [Get Customer Payment Methods](../../doc/controllers/customer.md#get-customer-payment-methods)
* [Merge Customer](../../doc/controllers/customer.md#merge-customer)
* [Merge Duplicate Customers](../../doc/controllers/customer.md#merge-duplicate-customers)
* [Unmerge Customer](../../doc/controllers/customer.md#unmerge-customer)


# Get Customers

```java
CompletableFuture<ApiResponse<Object>> getCustomersAsync(
    final Integer page,
    final Integer perPage,
    final String keywords)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | `Integer` | Query, Optional | Page number for pagination |
| `perPage` | `Integer` | Query, Optional | Number of items per page |
| `keywords` | `String` | Query, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type `Object`.

## Example Usage

```java
Integer page = 1;
Integer perPage = 10;
String keywords = "string";

customerApi.getCustomersAsync(page, perPage, keywords).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post Customer

```java
CompletableFuture<ApiResponse<Object>> postCustomerAsync(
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

customerApi.postCustomerAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Customer Bulk

```java
CompletableFuture<ApiResponse<Void>> deleteCustomerBulkAsync(
    final DeleteCustomerBulkRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`DeleteCustomerBulkRequestBodyJson`](../../doc/models/delete-customer-bulk-request-body-json.md) | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
DeleteCustomerBulkRequestBodyJson body = new DeleteCustomerBulkRequestBodyJson.Builder()
    .ids(Arrays.asList(
        UUID.fromString("f48f0a02-1cad-4651-8ae4-6c707231f0f3")
    ))
    .build();

customerApi.deleteCustomerBulkAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Restore Customer Bulk

```java
CompletableFuture<ApiResponse<Void>> putRestoreCustomerBulkAsync(
    final PutRestoreCustomerBulkRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PutRestoreCustomerBulkRequestBodyJson`](../../doc/models/put-restore-customer-bulk-request-body-json.md) | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
PutRestoreCustomerBulkRequestBodyJson body = new PutRestoreCustomerBulkRequestBodyJson.Builder()
    .ids(Arrays.asList(
        UUID.fromString("162e114c-e700-4bf6-a82b-e896e9189445")
    ))
    .build();

customerApi.putRestoreCustomerBulkAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post Find or Create Customer

```java
CompletableFuture<ApiResponse<Object>> postFindOrCreateCustomerAsync(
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

customerApi.postFindOrCreateCustomerAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Customer

```java
CompletableFuture<ApiResponse<Object>> getCustomerAsync(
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
UUID id = UUID.fromString("de697049-1950-40ea-993c-a20f21630e23");

customerApi.getCustomerAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Customer

```java
CompletableFuture<ApiResponse<Void>> putCustomerAsync(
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
UUID id = UUID.fromString("aafc5822-62f4-437a-9d61-ce48b0ea0bb4");
Object body = ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}");

customerApi.putCustomerAsync(id, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Customer

```java
CompletableFuture<ApiResponse<Void>> deleteCustomerAsync(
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
UUID id = UUID.fromString("6b8eccd0-436a-4ccb-8f43-910bd91c71bf");

customerApi.deleteCustomerAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Restore Customer

```java
CompletableFuture<ApiResponse<Void>> putRestoreCustomerAsync(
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
UUID id = UUID.fromString("d03da812-92f2-4a62-ba2f-dc23cdada558");

customerApi.putRestoreCustomerAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Customer Files

```java
CompletableFuture<ApiResponse<Void>> getCustomerFilesAsync(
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
UUID id = UUID.fromString("c267a245-f412-48aa-b7e7-2245a9f5496e");

customerApi.getCustomerFilesAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Customer Payment Methods

```java
CompletableFuture<ApiResponse<List<Object>>> getCustomerPaymentMethodsAsync(
    final UUID id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type `List<Object>`.

## Example Usage

```java
UUID id = UUID.fromString("66a8212b-ce68-420d-a961-0f845c6a7607");

customerApi.getCustomerPaymentMethodsAsync(id).thenAccept(result -> {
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


# Merge Customer

```java
CompletableFuture<ApiResponse<Void>> mergeCustomerAsync(
    final UUID id,
    final MergeCustomerRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID` | Template, Required | - |
| `body` | [`MergeCustomerRequestBodyJson`](../../doc/models/merge-customer-request-body-json.md) | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
UUID id = UUID.fromString("baebe10b-4bac-4358-8ab1-c86f8e5a79fb");
MergeCustomerRequestBodyJson body = new MergeCustomerRequestBodyJson.Builder()
    .duplicates(Arrays.asList(
        UUID.fromString("7d29292f-b705-4d68-91ef-f85dc49a187b")
    ))
    .build();

customerApi.mergeCustomerAsync(id, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Merge Duplicate Customers

```java
CompletableFuture<ApiResponse<Void>> mergeDuplicateCustomersAsync(
    final UUID id,
    final Object body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID` | Template, Required | - |
| `body` | `Object` | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
UUID id = UUID.fromString("be5c8e68-449d-46ee-890e-138a4f77e22d");

customerApi.mergeDuplicateCustomersAsync(id, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Unmerge Customer

```java
CompletableFuture<ApiResponse<Void>> unmergeCustomerAsync(
    final UUID id,
    final UUID mergeId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID` | Template, Required | - |
| `mergeId` | `UUID` | Template, Required | - |

## Response Type

`void`

## Example Usage

```java
UUID id = UUID.fromString("385d5325-aadd-4a9f-b31b-2a90af8e5880");
UUID mergeId = UUID.fromString("bc0f1577-71e0-4199-8f94-2637605e3bf0");

customerApi.unmergeCustomerAsync(id, mergeId).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

