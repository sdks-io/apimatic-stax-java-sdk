# Dispute File

```java
DisputeFileApi disputeFileApi = client.getDisputeFileApi();
```

## Class Name

`DisputeFileApi`

## Methods

* [Post Dispute File](../../doc/controllers/dispute-file.md#post-dispute-file)
* [Delete Dispute File](../../doc/controllers/dispute-file.md#delete-dispute-file)


# Post Dispute File

```java
CompletableFuture<ApiResponse<Void>> postDisputeFileAsync(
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
disputeFileApi.postDisputeFileAsync(null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Dispute File

```java
CompletableFuture<ApiResponse<Void>> deleteDisputeFileAsync(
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
UUID id = UUID.fromString("82163d6a-fd6c-448d-a6b5-faf4fb5fb262");

disputeFileApi.deleteDisputeFileAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

