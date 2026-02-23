# User Admin

```java
UserAdminApi userAdminApi = client.getUserAdminApi();
```

## Class Name

`UserAdminApi`

## Methods

* [Admin Get Users](../../doc/controllers/user-admin.md#admin-get-users)
* [Admin Post User](../../doc/controllers/user-admin.md#admin-post-user)
* [Admin Get User](../../doc/controllers/user-admin.md#admin-get-user)
* [Admin Put User](../../doc/controllers/user-admin.md#admin-put-user)
* [Admin Delete User](../../doc/controllers/user-admin.md#admin-delete-user)
* [Admin Put Resend Verification](../../doc/controllers/user-admin.md#admin-put-resend-verification)
* [Admin Restore User](../../doc/controllers/user-admin.md#admin-restore-user)
* [Admin Get Weekly Summaries](../../doc/controllers/user-admin.md#admin-get-weekly-summaries)


# Admin Get Users

```java
CompletableFuture<ApiResponse<Void>> adminGetUsersAsync()
```

## Response Type

`void`

## Example Usage

```java
userAdminApi.adminGetUsersAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Admin Post User

```java
CompletableFuture<ApiResponse<Void>> adminPostUserAsync(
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

userAdminApi.adminPostUserAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Admin Get User

```java
CompletableFuture<ApiResponse<Void>> adminGetUserAsync(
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
UUID id = UUID.fromString("19037bb1-2d76-4602-8296-4c8e617e6d08");

userAdminApi.adminGetUserAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Admin Put User

```java
CompletableFuture<ApiResponse<Void>> adminPutUserAsync(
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
UUID id = UUID.fromString("5eab8ad9-01f2-43a9-94a5-fa1f2f654acd");

userAdminApi.adminPutUserAsync(id, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Admin Delete User

```java
CompletableFuture<ApiResponse<Void>> adminDeleteUserAsync(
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
UUID id = UUID.fromString("8ea20e7d-3c45-4edb-8207-c52aace36cad");

userAdminApi.adminDeleteUserAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Admin Put Resend Verification

```java
CompletableFuture<ApiResponse<Void>> adminPutResendVerificationAsync(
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
UUID id = UUID.fromString("64d753e3-8971-4fb8-83fd-22d2ade37377");

userAdminApi.adminPutResendVerificationAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Admin Restore User

```java
CompletableFuture<ApiResponse<Void>> adminRestoreUserAsync(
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
UUID id = UUID.fromString("d731918f-8f1f-4b2e-bc4e-602166dac094");

userAdminApi.adminRestoreUserAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Admin Get Weekly Summaries

```java
CompletableFuture<ApiResponse<Void>> adminGetWeeklySummariesAsync(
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
UUID id = UUID.fromString("8fe67a3e-a425-462c-b6e5-5407166abdae");

userAdminApi.adminGetWeeklySummariesAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

