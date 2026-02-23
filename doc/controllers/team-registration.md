# Team Registration

```csharp
TeamRegistrationApi teamRegistrationApi = client.TeamRegistrationApi;
```

## Class Name

`TeamRegistrationApi`

## Methods

* [Get Team Registration](../../doc/controllers/team-registration.md#get-team-registration)
* [Put Team Registration](../../doc/controllers/team-registration.md#put-team-registration)
* [Put Registration Sign](../../doc/controllers/team-registration.md#put-registration-sign)
* [Put Auto Verification Accept](../../doc/controllers/team-registration.md#put-auto-verification-accept)
* [Post Team Registration File](../../doc/controllers/team-registration.md#post-team-registration-file)
* [Put Team Registration File](../../doc/controllers/team-registration.md#put-team-registration-file)
* [Delete Team Registration File](../../doc/controllers/team-registration.md#delete-team-registration-file)
* [Get Registration for Merchant](../../doc/controllers/team-registration.md#get-registration-for-merchant)


# Get Team Registration

```csharp
GetTeamRegistrationAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type object.

## Example Usage

```csharp
try
{
    ApiResponse<object> result = await teamRegistrationApi.GetTeamRegistrationAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Team Registration

```csharp
PutTeamRegistrationAsync(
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
    await teamRegistrationApi.PutTeamRegistrationAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Registration Sign

```csharp
PutRegistrationSignAsync(
    Models.PutRegistrationSignRequestBodyJson body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PutRegistrationSignRequestBodyJson`](../../doc/models/put-registration-sign-request-body-json.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
PutRegistrationSignRequestBodyJson body = new PutRegistrationSignRequestBodyJson
{
    Signature = "string",
};

try
{
    await teamRegistrationApi.PutRegistrationSignAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Auto Verification Accept

```csharp
PutAutoVerificationAcceptAsync()
```

## Response Type

`Task`

## Example Usage

```csharp
try
{
    await teamRegistrationApi.PutAutoVerificationAcceptAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Team Registration File

```csharp
PostTeamRegistrationFileAsync(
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
    await teamRegistrationApi.PostTeamRegistrationFileAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Team Registration File

```csharp
PutTeamRegistrationFileAsync(
    Guid fileId,
    FileStreamInfo file = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fileId` | `Guid` | Template, Required | - |
| `file` | `FileStreamInfo` | Form, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid fileId = new Guid("acbfefb7-8abe-40bf-9281-4178ba272f47");
try
{
    await teamRegistrationApi.PutTeamRegistrationFileAsync(fileId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Delete Team Registration File

```csharp
DeleteTeamRegistrationFileAsync(
    Guid fileId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `fileId` | `Guid` | Template, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid fileId = new Guid("8164b35b-f2db-4a38-962f-90f4b1bdc6a3");
try
{
    await teamRegistrationApi.DeleteTeamRegistrationFileAsync(fileId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Registration for Merchant

```csharp
GetRegistrationForMerchantAsync(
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
Guid id = new Guid("6fd1b462-554c-4fc0-8f18-334df92cdaca");
try
{
    await teamRegistrationApi.GetRegistrationForMerchantAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

