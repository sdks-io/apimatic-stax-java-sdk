# Reporting

Reporting and summaries

```java
ReportingApi reportingApi = client.getReportingApi();
```

## Class Name

`ReportingApi`

## Methods

* [Get Report](../../doc/controllers/reporting.md#get-report)
* [Get Team Summary](../../doc/controllers/reporting.md#get-team-summary)


# Get Report

```java
CompletableFuture<ApiResponse<Void>> getReportAsync(
    final LocalDate startDate,
    final LocalDate endDate)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `startDate` | `LocalDate` | Query, Optional | - |
| `endDate` | `LocalDate` | Query, Optional | - |

## Response Type

`void`

## Example Usage

```java
LocalDate startDate = DateTimeHelper.fromSimpleDate("2026-02-19");
LocalDate endDate = DateTimeHelper.fromSimpleDate("2026-02-19");

reportingApi.getReportAsync(startDate, endDate).thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```


# Get Team Summary

```java
CompletableFuture<ApiResponse<Void>> getTeamSummaryAsync()
```

## Response Type

`void`

## Example Usage

```java
reportingApi.getTeamSummaryAsync().thenAccept(result -> {
    // TODO success callback handler
    System.out.println(result);
}).exceptionally(exception -> {
    // TODO failure callback handler
    exception.printStackTrace();
    return null;
});
```

