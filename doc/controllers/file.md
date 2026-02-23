# File

File management

```java
FileApi fileApi = client.getFileApi();
```

## Class Name

`FileApi`

## Methods

* [Get Files](../../doc/controllers/file.md#get-files)
* [Post File](../../doc/controllers/file.md#post-file)
* [Get File Tags](../../doc/controllers/file.md#get-file-tags)
* [Get File](../../doc/controllers/file.md#get-file)
* [Put File](../../doc/controllers/file.md#put-file)
* [Delete File](../../doc/controllers/file.md#delete-file)


# Get Files

```java
CompletableFuture<ApiResponse<Void>> getFilesAsync()
```

## Response Type

`void`

## Example Usage

```java
fileApi.getFilesAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post File

```java
CompletableFuture<ApiResponse<Void>> postFileAsync(
    final FileWrapper file,
    final String tag)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `file` | `FileWrapper` | Form, Optional | - |
| `tag` | `String` | Form, Optional | - |

## Response Type

`void`

## Example Usage

```java
String tag = "string";

fileApi.postFileAsync(null, tag).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get File Tags

```java
CompletableFuture<ApiResponse<Void>> getFileTagsAsync()
```

## Response Type

`void`

## Example Usage

```java
fileApi.getFileTagsAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get File

```java
CompletableFuture<ApiResponse<Void>> getFileAsync(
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
UUID id = UUID.fromString("dd3c3b8c-5e0e-41ac-95be-dc0a109c6df0");

fileApi.getFileAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put File

```java
CompletableFuture<ApiResponse<Void>> putFileAsync(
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
UUID id = UUID.fromString("c5cb4536-371a-4267-8b35-d4657799c4d4");

fileApi.putFileAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete File

```java
CompletableFuture<ApiResponse<Void>> deleteFileAsync(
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
UUID id = UUID.fromString("8c88111b-bb59-444a-b21c-0808b5858d1b");

fileApi.deleteFileAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

