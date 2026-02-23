# Team API Keys

```csharp
TeamApiKeysApi teamApiKeysApi = client.TeamApiKeysApi;
```

## Class Name

`TeamApiKeysApi`

## Methods

* [Get Ephemeral Token Root](../../doc/controllers/team-api-keys.md#get-ephemeral-token-root)
* [Get Team Api Keys](../../doc/controllers/team-api-keys.md#get-team-api-keys)
* [Post Team Api Key](../../doc/controllers/team-api-keys.md#post-team-api-key)
* [Get Ephemeral Token](../../doc/controllers/team-api-keys.md#get-ephemeral-token)
* [Get Team Api Key](../../doc/controllers/team-api-keys.md#get-team-api-key)
* [Put Team Api Key](../../doc/controllers/team-api-keys.md#put-team-api-key)
* [Delete Team Api Key](../../doc/controllers/team-api-keys.md#delete-team-api-key)


# Get Ephemeral Token Root

```csharp
GetEphemeralTokenRootAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetEphemeralTokenRootResponse200Json](../../doc/models/get-ephemeral-token-root-response-200-json.md).

## Example Usage

```csharp
try
{
    ApiResponse<GetEphemeralTokenRootResponse200Json> result = await teamApiKeysApi.GetEphemeralTokenRootAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Team Api Keys

```csharp
GetTeamApiKeysAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type object.

## Example Usage

```csharp
try
{
    ApiResponse<object> result = await teamApiKeysApi.GetTeamApiKeysAsync();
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


# Post Team Api Key

```csharp
PostTeamApiKeyAsync(
    object body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `object` | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type object.

## Example Usage

```csharp
object body = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}");
try
{
    ApiResponse<object> result = await teamApiKeysApi.PostTeamApiKeyAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Ephemeral Token

```csharp
GetEphemeralTokenAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.GetEphemeralTokenResponse200Json](../../doc/models/get-ephemeral-token-response-200-json.md).

## Example Usage

```csharp
try
{
    ApiResponse<GetEphemeralTokenResponse200Json> result = await teamApiKeysApi.GetEphemeralTokenAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Team Api Key

```csharp
GetTeamApiKeyAsync(
    Guid id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type object.

## Example Usage

```csharp
Guid id = new Guid("9d376b36-5830-4223-a19b-63332e894b5b");
try
{
    ApiResponse<object> result = await teamApiKeysApi.GetTeamApiKeyAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Team Api Key

```csharp
PutTeamApiKeyAsync(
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
Guid id = new Guid("582f3004-6e54-4af8-b3ed-dfd3a7d5cb2a");
object body = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}");
try
{
    await teamApiKeysApi.PutTeamApiKeyAsync(
        id,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Delete Team Api Key

```csharp
DeleteTeamApiKeyAsync(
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
Guid id = new Guid("9ab156f0-7b75-47f5-85fc-0800e7eaefb3");
try
{
    await teamApiKeysApi.DeleteTeamApiKeyAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

