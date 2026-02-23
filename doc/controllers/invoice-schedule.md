# Invoice Schedule

```csharp
InvoiceScheduleApi invoiceScheduleApi = client.InvoiceScheduleApi;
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

```csharp
GetInvoiceSchedulesAsync()
```

## Response Type

`Task`

## Example Usage

```csharp
try
{
    await invoiceScheduleApi.GetInvoiceSchedulesAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Invoice Schedule

```csharp
PostInvoiceScheduleAsync(
    object body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `object` | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
object body = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}");
try
{
    await invoiceScheduleApi.PostInvoiceScheduleAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Invoice Schedule

```csharp
GetInvoiceScheduleAsync(
    Guid id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("ce6d23af-9692-48be-a969-289b4c8abb09");
try
{
    await invoiceScheduleApi.GetInvoiceScheduleAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Invoice Schedule

```csharp
PutInvoiceScheduleAsync(
    Guid id,
    object body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |
| `body` | `object` | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("af0a2db2-0c94-479d-a007-a648eba1b86a");
object body = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}");
try
{
    await invoiceScheduleApi.PutInvoiceScheduleAsync(
        id,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Delete Invoice Schedule

```csharp
DeleteInvoiceScheduleAsync(
    Guid id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("0dc97b8a-6b9e-4ee8-9566-71751bc1c77d");
try
{
    await invoiceScheduleApi.DeleteInvoiceScheduleAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

