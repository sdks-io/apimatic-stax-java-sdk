# Invoice Schedule

```java
InvoiceScheduleApi invoiceScheduleApi = client.getInvoiceScheduleApi();
```

## Class Name

`InvoiceScheduleApi`

## Methods

* [Get Invoice Schedules](../../doc/controllers/invoice-schedule.md#get-invoice-schedules)
* [Post Invoice Schedule](../../doc/controllers/invoice-schedule.md#post-invoice-schedule)
* [Get Invoice Schedule](../../doc/controllers/invoice-schedule.md#get-invoice-schedule)
* [Put Invoice Schedule](../../doc/controllers/invoice-schedule.md#put-invoice-schedule)
* [Delete Invoice Schedule](../../doc/controllers/invoice-schedule.md#delete-invoice-schedule)


# Get Invoice Schedules

```java
CompletableFuture<ApiResponse<Void>> getInvoiceSchedulesAsync()
```

## Response Type

`void`

## Example Usage

```java
invoiceScheduleApi.getInvoiceSchedulesAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post Invoice Schedule

```java
CompletableFuture<ApiResponse<Void>> postInvoiceScheduleAsync(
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

invoiceScheduleApi.postInvoiceScheduleAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Invoice Schedule

```java
CompletableFuture<ApiResponse<Void>> getInvoiceScheduleAsync(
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
UUID id = UUID.fromString("ce6d23af-9692-48be-a969-289b4c8abb09");

invoiceScheduleApi.getInvoiceScheduleAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Invoice Schedule

```java
CompletableFuture<ApiResponse<Void>> putInvoiceScheduleAsync(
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
UUID id = UUID.fromString("af0a2db2-0c94-479d-a007-a648eba1b86a");
Object body = ApiHelper.deserialize("{\"key1\":\"val1\",\"key2\":\"val2\"}");

invoiceScheduleApi.putInvoiceScheduleAsync(id, body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Delete Invoice Schedule

```java
CompletableFuture<ApiResponse<Void>> deleteInvoiceScheduleAsync(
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
UUID id = UUID.fromString("0dc97b8a-6b9e-4ee8-9566-71751bc1c77d");

invoiceScheduleApi.deleteInvoiceScheduleAsync(id).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

