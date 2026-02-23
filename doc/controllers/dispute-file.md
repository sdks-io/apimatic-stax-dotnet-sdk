# Dispute File

```csharp
DisputeFileApi disputeFileApi = client.DisputeFileApi;
```

## Class Name

`DisputeFileApi`

## Methods

* [Post Dispute File](../../doc/controllers/dispute-file.md#post-dispute-file)
* [Delete Dispute File](../../doc/controllers/dispute-file.md#delete-dispute-file)


# Post Dispute File

```csharp
PostDisputeFileAsync(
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
    await disputeFileApi.PostDisputeFileAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Delete Dispute File

```csharp
DeleteDisputeFileAsync(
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
Guid id = new Guid("82163d6a-fd6c-448d-a6b5-faf4fb5fb262");
try
{
    await disputeFileApi.DeleteDisputeFileAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

