# Team Funding Accounts

```csharp
TeamFundingAccountsApi teamFundingAccountsApi = client.TeamFundingAccountsApi;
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

```csharp
GetTeamFundingAccountsAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type object.

## Example Usage

```csharp
try
{
    ApiResponse<object> result = await teamFundingAccountsApi.GetTeamFundingAccountsAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

## Example Response

```
[
  null
]
```


# Create Team Funding Account

```csharp
CreateTeamFundingAccountAsync(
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
    await teamFundingAccountsApi.CreateTeamFundingAccountAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Team Funding Account

```csharp
GetTeamFundingAccountAsync(
    Guid accountId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountId` | `Guid` | Template, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid accountId = new Guid("c154d109-b3d2-42b1-bede-f4f799ff5aba");
try
{
    await teamFundingAccountsApi.GetTeamFundingAccountAsync(accountId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Update Team Funding Account

```csharp
UpdateTeamFundingAccountAsync(
    Guid accountId,
    object body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountId` | `Guid` | Template, Required | - |
| `body` | `object` | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid accountId = new Guid("461ba183-9c75-4c18-afe7-1e056f8b0c51");
object body = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}");
try
{
    await teamFundingAccountsApi.UpdateTeamFundingAccountAsync(
        accountId,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Delete Team Funding Account

```csharp
DeleteTeamFundingAccountAsync(
    Guid accountId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountId` | `Guid` | Template, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid accountId = new Guid("9ec20974-2e06-4a10-a450-48d7beba69c5");
try
{
    await teamFundingAccountsApi.DeleteTeamFundingAccountAsync(accountId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Team Funding Account File

```csharp
PostTeamFundingAccountFileAsync(
    Guid accountId,
    FileStreamInfo file = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountId` | `Guid` | Template, Required | - |
| `file` | `FileStreamInfo` | Form, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid accountId = new Guid("97278b3b-aae5-4030-9b48-dae874ed92ec");
try
{
    await teamFundingAccountsApi.PostTeamFundingAccountFileAsync(accountId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Delete Team Funding Account File

```csharp
DeleteTeamFundingAccountFileAsync(
    Guid accountId,
    Guid fileId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountId` | `Guid` | Template, Required | - |
| `fileId` | `Guid` | Template, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid accountId = new Guid("1601cfa4-894c-4e97-b5a0-df16d59393a8");
Guid fileId = new Guid("af2008a7-9a87-4494-a096-cd4eab14079b");
try
{
    await teamFundingAccountsApi.DeleteTeamFundingAccountFileAsync(
        accountId,
        fileId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Team Funding Account Files

```csharp
GetTeamFundingAccountFilesAsync(
    Guid accountId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `accountId` | `Guid` | Template, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid accountId = new Guid("48a386e9-192c-4b04-a3b2-0cd43650d865");
try
{
    await teamFundingAccountsApi.GetTeamFundingAccountFilesAsync(accountId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

