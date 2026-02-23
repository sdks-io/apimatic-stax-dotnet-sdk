# Reporting

Reporting and summaries

```csharp
ReportingApi reportingApi = client.ReportingApi;
```

## Class Name

`ReportingApi`

## Methods

* [Get Report](../../doc/controllers/reporting.md#get-report)
* [Get Team Summary](../../doc/controllers/reporting.md#get-team-summary)


# Get Report

```csharp
GetReportAsync(
    DateTime? startDate = null,
    DateTime? endDate = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `startDate` | `DateTime?` | Query, Optional | - |
| `endDate` | `DateTime?` | Query, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
DateTime? startDate = DateTime.Parse("2026-02-19");
DateTime? endDate = DateTime.Parse("2026-02-19");
try
{
    await reportingApi.GetReportAsync(
        startDate,
        endDate
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Team Summary

```csharp
GetTeamSummaryAsync()
```

## Response Type

`Task`

## Example Usage

```csharp
try
{
    await reportingApi.GetTeamSummaryAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

