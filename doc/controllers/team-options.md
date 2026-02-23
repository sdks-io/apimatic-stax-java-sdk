# Team Options

```java
TeamOptionsApi teamOptionsApi = client.getTeamOptionsApi();
```

## Class Name

`TeamOptionsApi`

## Methods

* [Get Team Option](../../doc/controllers/team-options.md#get-team-option)
* [Put Team Option](../../doc/controllers/team-options.md#put-team-option)
* [Put Team Options Batch](../../doc/controllers/team-options.md#put-team-options-batch)
* [Post Team Branding](../../doc/controllers/team-options.md#post-team-branding)
* [Put Set Plan](../../doc/controllers/team-options.md#put-set-plan)
* [Put Set Gateway](../../doc/controllers/team-options.md#put-set-gateway)
* [Put Invoice Reference Numbers](../../doc/controllers/team-options.md#put-invoice-reference-numbers)


# Get Team Option

```java
CompletableFuture<ApiResponse<Void>> getTeamOptionAsync(
    final String option)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `option` | `String` | Template, Required | - |

## Response Type

`void`

## Example Usage

```java
String option = "string";

teamOptionsApi.getTeamOptionAsync(option).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Team Option

```java
CompletableFuture<ApiResponse<Void>> putTeamOptionAsync(
    final String option,
    final Object body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `option` | `String` | Template, Required | - |
| `body` | `Object` | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
String option = "string";

teamOptionsApi.putTeamOptionAsync(option, null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Team Options Batch

```java
CompletableFuture<ApiResponse<Void>> putTeamOptionsBatchAsync(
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
teamOptionsApi.putTeamOptionsBatchAsync(null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Post Team Branding

```java
CompletableFuture<ApiResponse<Void>> postTeamBrandingAsync(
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
teamOptionsApi.postTeamBrandingAsync(null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Set Plan

```java
CompletableFuture<ApiResponse<Void>> putSetPlanAsync(
    final PutSetPlanRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PutSetPlanRequestBodyJson`](../../doc/models/put-set-plan-request-body-json.md) | Body, Optional | - |

## Response Type

`void`

## Example Usage

```java
PutSetPlanRequestBodyJson body = new PutSetPlanRequestBodyJson.Builder()
    .plan("string")
    .build();

teamOptionsApi.putSetPlanAsync(body).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Set Gateway

```java
CompletableFuture<ApiResponse<Void>> putSetGatewayAsync(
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
teamOptionsApi.putSetGatewayAsync(null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Put Invoice Reference Numbers

```java
CompletableFuture<ApiResponse<Void>> putInvoiceReferenceNumbersAsync(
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
teamOptionsApi.putInvoiceReferenceNumbersAsync(null).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

