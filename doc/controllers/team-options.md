# Team Options

```csharp
TeamOptionsApi teamOptionsApi = client.TeamOptionsApi;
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

```csharp
GetTeamOptionAsync(
    string option)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `option` | `string` | Template, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
string option = "string";
try
{
    await teamOptionsApi.GetTeamOptionAsync(option);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Team Option

```csharp
PutTeamOptionAsync(
    string option,
    object body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `option` | `string` | Template, Required | - |
| `body` | `object` | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
string option = "string";
try
{
    await teamOptionsApi.PutTeamOptionAsync(option);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Team Options Batch

```csharp
PutTeamOptionsBatchAsync(
    object body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `object` | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
try
{
    await teamOptionsApi.PutTeamOptionsBatchAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Team Branding

```csharp
PostTeamBrandingAsync(
    FileStreamInfo file = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `file` | `FileStreamInfo` | Form, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
try
{
    await teamOptionsApi.PostTeamBrandingAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Set Plan

```csharp
PutSetPlanAsync(
    Models.PutSetPlanRequestBodyJson body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PutSetPlanRequestBodyJson`](../../doc/models/put-set-plan-request-body-json.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
PutSetPlanRequestBodyJson body = new PutSetPlanRequestBodyJson
{
    Plan = "string",
};

try
{
    await teamOptionsApi.PutSetPlanAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Set Gateway

```csharp
PutSetGatewayAsync(
    object body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `object` | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
try
{
    await teamOptionsApi.PutSetGatewayAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Invoice Reference Numbers

```csharp
PutInvoiceReferenceNumbersAsync(
    object body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `object` | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
try
{
    await teamOptionsApi.PutInvoiceReferenceNumbersAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

