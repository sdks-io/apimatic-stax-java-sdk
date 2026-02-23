# Team Funding Accounts

```java
TeamFundingAccountsApi teamFundingAccountsApi = client.getTeamFundingAccountsApi();
```

## Class Name

`TeamFundingAccountsApi`

## Methods

* [Get Team Funding Accounts](../../doc/controllers/team-funding-accounts.md#get-team-funding-accounts)
* [Create Team Funding Account](../../doc/controllers/team-funding-accounts.md#create-team-funding-account)
* [Get Team Funding Account](../../doc/controllers/team-funding-accounts.md#get-team-funding-account)
* [Update Team Funding Account](../../doc/controllers/team-funding-accounts.md#update-team-funding-account)
* [Delete Team Funding Account](../../doc/controllers/team-funding-accounts.md#delete-team-funding-account)
* [Post Team Funding Account File](../../doc/controllers/team-funding-accounts.md#post-team-funding-account-file)
* [Delete Team Funding Account File](../../doc/controllers/team-funding-accounts.md#delete-team-funding-account-file)
* [Get Team Funding Account Files](../../doc/controllers/team-funding-accounts.md#get-team-funding-account-files)


# Get Team Funding Accounts

```java
CompletableFuture<ApiResponse<List<Object>>> getTeamFundingAccountsAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `getResult()` getter of this instance returns the response data which is of type `List<Object>`.

## Example Usage

```java
teamFundingAccountsApi.getTeamFundingAccountsAsync().thenAccept(result -> {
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


# Create Team Funding Account

```java
CompletableFuture<ApiResponse<Void>> createTeamFundingAccountAsync(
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

teamFundingAccountsApi.createTeamFundingAccountAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Team Funding Account

```java
CompletableFuture<ApiResponse<Void>> getTeamFundingAccountAsync(
    final UUID accountId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountId` | `UUID` | Template, Required | - |

## Response Type

`void`

## Example Usage

```java
UUID accountId = UUID.fromString("c154d109-b3d2-42b1-bede-f4f799ff5aba");

teamFundingAccountsApi.getTeamFundingAccountAsync(accountId).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Update Team Funding Account

```java
CompletableFuture<ApiResponse<Void>> updateTeamFundingAccountAsync(
    final UUID accountId,
    final Object body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountId` | `UUID` | Template, Required | - |
| `body` | `Object` | Body, Required | - |

## Response Type

`void`

## Example Usage

```java
UUID accountId = UUID.fromString("461ba183-9c75-4c18-afe7-1e056f8b0c51");
Object body = ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}");

teamFundingAccountsApi.updateTeamFundingAccountAsync(accountId, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Team Funding Account

```java
CompletableFuture<ApiResponse<Void>> deleteTeamFundingAccountAsync(
    final UUID accountId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountId` | `UUID` | Template, Required | - |

## Response Type

`void`

## Example Usage

```java
UUID accountId = UUID.fromString("9ec20974-2e06-4a10-a450-48d7beba69c5");

teamFundingAccountsApi.deleteTeamFundingAccountAsync(accountId).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post Team Funding Account File

```java
CompletableFuture<ApiResponse<Void>> postTeamFundingAccountFileAsync(
    final UUID accountId,
    final FileWrapper file)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountId` | `UUID` | Template, Required | - |
| `file` | `FileWrapper` | Form, Optional | - |

## Response Type

`void`

## Example Usage

```java
UUID accountId = UUID.fromString("97278b3b-aae5-4030-9b48-dae874ed92ec");

teamFundingAccountsApi.postTeamFundingAccountFileAsync(accountId, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Team Funding Account File

```java
CompletableFuture<ApiResponse<Void>> deleteTeamFundingAccountFileAsync(
    final UUID accountId,
    final UUID fileId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountId` | `UUID` | Template, Required | - |
| `fileId` | `UUID` | Template, Required | - |

## Response Type

`void`

## Example Usage

```java
UUID accountId = UUID.fromString("1601cfa4-894c-4e97-b5a0-df16d59393a8");
UUID fileId = UUID.fromString("af2008a7-9a87-4494-a096-cd4eab14079b");

teamFundingAccountsApi.deleteTeamFundingAccountFileAsync(accountId, fileId).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Team Funding Account Files

```java
CompletableFuture<ApiResponse<Void>> getTeamFundingAccountFilesAsync(
    final UUID accountId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountId` | `UUID` | Template, Required | - |

## Response Type

`void`

## Example Usage

```java
UUID accountId = UUID.fromString("48a386e9-192c-4b04-a3b2-0cd43650d865");

teamFundingAccountsApi.getTeamFundingAccountFilesAsync(accountId).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

