# Team Users

```java
TeamUsersApi teamUsersApi = client.getTeamUsersApi();
```

## Class Name

`TeamUsersApi`

## Methods

* [Get Team Users](../../doc/controllers/team-users.md#get-team-users)
* [Post Team User](../../doc/controllers/team-users.md#post-team-user)
* [Get Team User Ids](../../doc/controllers/team-users.md#get-team-user-ids)
* [Get Team User](../../doc/controllers/team-users.md#get-team-user)
* [Put Team User](../../doc/controllers/team-users.md#put-team-user)
* [Put User Merchant Option](../../doc/controllers/team-users.md#put-user-merchant-option)


# Get Team Users

```java
CompletableFuture<ApiResponse<Object>> getTeamUsersAsync(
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

teamUsersApi.getTeamUsersAsync(page, perPage).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post Team User

```java
CompletableFuture<ApiResponse<Object>> postTeamUserAsync(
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

teamUsersApi.postTeamUserAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Team User Ids

```java
CompletableFuture<ApiResponse<List<UUID>>> getTeamUserIdsAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type `List<UUID>`.

## Example Usage

```java
teamUsersApi.getTeamUserIdsAsync().thenAccept(result -> {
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
  "98a9d57d-b25d-47f7-9ee0-e94af9b29955"
]
```


# Get Team User

```java
CompletableFuture<ApiResponse<Object>> getTeamUserAsync(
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
UUID id = UUID.fromString("62f95e70-66c6-461f-9f5b-bc25a310264d");

teamUsersApi.getTeamUserAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Team User

```java
CompletableFuture<ApiResponse<Void>> putTeamUserAsync(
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
UUID id = UUID.fromString("b4dd56cd-e3c9-4455-a03d-811da71cf380");
Object body = ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}");

teamUsersApi.putTeamUserAsync(id, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put User Merchant Option

```java
CompletableFuture<ApiResponse<Void>> putUserMerchantOptionAsync(
    final UUID id,
    final String option,
    final Object body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `UUID` | Template, Required | - |
| `option` | `String` | Template, Required | - |
| `body` | `Object` | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
UUID id = UUID.fromString("fdadc07a-2012-47ba-a979-74312d647c26");
String option = "string";

teamUsersApi.putUserMerchantOptionAsync(id, option, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

