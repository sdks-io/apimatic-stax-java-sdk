# Merchant Admin

```java
MerchantAdminApi merchantAdminApi = client.getMerchantAdminApi();
```

## Class Name

`MerchantAdminApi`

## Methods

* [Admin Get Merchants](../../doc/controllers/merchant-admin.md#admin-get-merchants)
* [Admin Post Merchant](../../doc/controllers/merchant-admin.md#admin-post-merchant)
* [Admin Get Merchant](../../doc/controllers/merchant-admin.md#admin-get-merchant)
* [Admin Put Merchant](../../doc/controllers/merchant-admin.md#admin-put-merchant)
* [Admin Delete Merchant](../../doc/controllers/merchant-admin.md#admin-delete-merchant)
* [Post Unassume Merchant](../../doc/controllers/merchant-admin.md#post-unassume-merchant)
* [Post Assume Merchant](../../doc/controllers/merchant-admin.md#post-assume-merchant)
* [Send Merchant Welcome](../../doc/controllers/merchant-admin.md#send-merchant-welcome)
* [Send Merchant ACH Rejection](../../doc/controllers/merchant-admin.md#send-merchant-ach-rejection)
* [Get Merchant Users](../../doc/controllers/merchant-admin.md#get-merchant-users)
* [Post Attach User](../../doc/controllers/merchant-admin.md#post-attach-user)
* [Put Attach User](../../doc/controllers/merchant-admin.md#put-attach-user)
* [Delete Unattach User](../../doc/controllers/merchant-admin.md#delete-unattach-user)
* [Admin Put User Merchant Option](../../doc/controllers/merchant-admin.md#admin-put-user-merchant-option)
* [Delete All Scheduled Invoices](../../doc/controllers/merchant-admin.md#delete-all-scheduled-invoices)


# Admin Get Merchants

```java
CompletableFuture<ApiResponse<Void>> adminGetMerchantsAsync()
```

## Response Type

`void`

## Example Usage

```java
merchantAdminApi.adminGetMerchantsAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Admin Post Merchant

```java
CompletableFuture<ApiResponse<Void>> adminPostMerchantAsync(
    final Object body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `Object` | Body, Required | - |

## Response Type

`void`

## Example Usage

```java
Object body = ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}");

merchantAdminApi.adminPostMerchantAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Admin Get Merchant

```java
CompletableFuture<ApiResponse<Void>> adminGetMerchantAsync(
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
UUID merchantId = UUID.fromString("272ca3e7-f600-4565-866d-6d86abc3134b");

merchantAdminApi.adminGetMerchantAsync(merchantId).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Admin Put Merchant

```java
CompletableFuture<ApiResponse<Void>> adminPutMerchantAsync(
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
UUID merchantId = UUID.fromString("d5bd3583-c466-4920-bc29-d9a79add866e");

merchantAdminApi.adminPutMerchantAsync(merchantId, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Admin Delete Merchant

```java
CompletableFuture<ApiResponse<Void>> adminDeleteMerchantAsync(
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
UUID merchantId = UUID.fromString("8e0a07c0-8d1c-4983-bb5f-312d2a13e573");

merchantAdminApi.adminDeleteMerchantAsync(merchantId).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post Unassume Merchant

```java
CompletableFuture<ApiResponse<Void>> postUnassumeMerchantAsync()
```

## Response Type

`void`

## Example Usage

```java
merchantAdminApi.postUnassumeMerchantAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post Assume Merchant

```java
CompletableFuture<ApiResponse<Void>> postAssumeMerchantAsync(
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
UUID merchantId = UUID.fromString("0a2bbe76-d32e-45a4-ac7b-c3be73c5c48a");

merchantAdminApi.postAssumeMerchantAsync(merchantId).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Send Merchant Welcome

```java
CompletableFuture<ApiResponse<Void>> sendMerchantWelcomeAsync(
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
UUID merchantId = UUID.fromString("e73074cc-d032-4741-866b-f74884d5bf83");

merchantAdminApi.sendMerchantWelcomeAsync(merchantId).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Send Merchant ACH Rejection

```java
CompletableFuture<ApiResponse<Void>> sendMerchantAchRejectionAsync(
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
UUID merchantId = UUID.fromString("eb8ed02e-8702-4a41-b49a-e8e2e12292f6");

merchantAdminApi.sendMerchantAchRejectionAsync(merchantId).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Merchant Users

```java
CompletableFuture<ApiResponse<Void>> getMerchantUsersAsync(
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
UUID merchantId = UUID.fromString("330f952b-52d1-428a-bab9-80327fdaa913");

merchantAdminApi.getMerchantUsersAsync(merchantId).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post Attach User

```java
CompletableFuture<ApiResponse<Void>> postAttachUserAsync(
    final UUID merchantId,
    final UUID id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `UUID` | Template, Required | - |
| `id` | `UUID` | Template, Required | - |

## Response Type

`void`

## Example Usage

```java
UUID merchantId = UUID.fromString("d0ef00bb-77de-459a-9138-e5755e06e39b");
UUID id = UUID.fromString("5a240a2d-ed9b-443a-ab39-8666de63e8b9");

merchantAdminApi.postAttachUserAsync(merchantId, id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Attach User

```java
CompletableFuture<ApiResponse<Void>> putAttachUserAsync(
    final UUID merchantId,
    final UUID id,
    final Object body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `UUID` | Template, Required | - |
| `id` | `UUID` | Template, Required | - |
| `body` | `Object` | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
UUID merchantId = UUID.fromString("ae192046-cdca-4dc8-8af9-9da2031a4057");
UUID id = UUID.fromString("1901ef23-b035-43ec-bb7c-a5db17827257");

merchantAdminApi.putAttachUserAsync(merchantId, id, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Unattach User

```java
CompletableFuture<ApiResponse<Void>> deleteUnattachUserAsync(
    final UUID merchantId,
    final UUID id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `UUID` | Template, Required | - |
| `id` | `UUID` | Template, Required | - |

## Response Type

`void`

## Example Usage

```java
UUID merchantId = UUID.fromString("8d206040-53d4-4e2c-b5cd-439b445b8500");
UUID id = UUID.fromString("32f93731-3052-4771-abc0-a087b7f4bfce");

merchantAdminApi.deleteUnattachUserAsync(merchantId, id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Admin Put User Merchant Option

```java
CompletableFuture<ApiResponse<Void>> adminPutUserMerchantOptionAsync(
    final UUID merchantId,
    final UUID id,
    final String option)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `UUID` | Template, Required | - |
| `id` | `UUID` | Template, Required | - |
| `option` | `String` | Template, Required | - |

## Response Type

`void`

## Example Usage

```java
UUID merchantId = UUID.fromString("1781409f-287d-45d9-af5d-08708d0da58a");
UUID id = UUID.fromString("bc260bdc-3e15-4c3d-abbd-bdba7df8dc6b");
String option = "string";

merchantAdminApi.adminPutUserMerchantOptionAsync(merchantId, id, option).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete All Scheduled Invoices

```java
CompletableFuture<ApiResponse<Void>> deleteAllScheduledInvoicesAsync(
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
UUID merchantId = UUID.fromString("8e0a07c0-8d1c-4983-bb5f-312d2a13e573");

merchantAdminApi.deleteAllScheduledInvoicesAsync(merchantId).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

