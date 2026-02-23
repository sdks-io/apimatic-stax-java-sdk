# Team Registration

```java
TeamRegistrationApi teamRegistrationApi = client.getTeamRegistrationApi();
```

## Class Name

`TeamRegistrationApi`

## Methods

* [Get Team Registration](../../doc/controllers/team-registration.md#get-team-registration)
* [Put Team Registration](../../doc/controllers/team-registration.md#put-team-registration)
* [Put Registration Sign](../../doc/controllers/team-registration.md#put-registration-sign)
* [Put Auto Verification Accept](../../doc/controllers/team-registration.md#put-auto-verification-accept)
* [Post Team Registration File](../../doc/controllers/team-registration.md#post-team-registration-file)
* [Put Team Registration File](../../doc/controllers/team-registration.md#put-team-registration-file)
* [Delete Team Registration File](../../doc/controllers/team-registration.md#delete-team-registration-file)
* [Get Registration for Merchant](../../doc/controllers/team-registration.md#get-registration-for-merchant)


# Get Team Registration

```java
CompletableFuture<ApiResponse<Object>> getTeamRegistrationAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type `Object`.

## Example Usage

```java
teamRegistrationApi.getTeamRegistrationAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Team Registration

```java
CompletableFuture<ApiResponse<Void>> putTeamRegistrationAsync(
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

teamRegistrationApi.putTeamRegistrationAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Registration Sign

```java
CompletableFuture<ApiResponse<Void>> putRegistrationSignAsync(
    final PutRegistrationSignRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PutRegistrationSignRequestBodyJson`](../../doc/models/put-registration-sign-request-body-json.md) | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
PutRegistrationSignRequestBodyJson body = new PutRegistrationSignRequestBodyJson.Builder()
    .signature("string")
    .build();

teamRegistrationApi.putRegistrationSignAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Auto Verification Accept

```java
CompletableFuture<ApiResponse<Void>> putAutoVerificationAcceptAsync()
```

## Response Type

`void`

## Example Usage

```java
teamRegistrationApi.putAutoVerificationAcceptAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post Team Registration File

```java
CompletableFuture<ApiResponse<Void>> postTeamRegistrationFileAsync(
    final FileWrapper file)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `file` | `FileWrapper` | Form, Optional | - |

## Response Type

`void`

## Example Usage

```java
teamRegistrationApi.postTeamRegistrationFileAsync(null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Team Registration File

```java
CompletableFuture<ApiResponse<Void>> putTeamRegistrationFileAsync(
    final UUID fileId,
    final FileWrapper file)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fileId` | `UUID` | Template, Required | - |
| `file` | `FileWrapper` | Form, Optional | - |

## Response Type

`void`

## Example Usage

```java
UUID fileId = UUID.fromString("acbfefb7-8abe-40bf-9281-4178ba272f47");

teamRegistrationApi.putTeamRegistrationFileAsync(fileId, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Team Registration File

```java
CompletableFuture<ApiResponse<Void>> deleteTeamRegistrationFileAsync(
    final UUID fileId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fileId` | `UUID` | Template, Required | - |

## Response Type

`void`

## Example Usage

```java
UUID fileId = UUID.fromString("8164b35b-f2db-4a38-962f-90f4b1bdc6a3");

teamRegistrationApi.deleteTeamRegistrationFileAsync(fileId).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Registration for Merchant

```java
CompletableFuture<ApiResponse<Void>> getRegistrationForMerchantAsync(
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
UUID id = UUID.fromString("6fd1b462-554c-4fc0-8f18-334df92cdaca");

teamRegistrationApi.getRegistrationForMerchantAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

