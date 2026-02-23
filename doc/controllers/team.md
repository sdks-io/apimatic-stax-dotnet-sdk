# Team

Team/merchant management

```csharp
TeamApi teamApi = client.TeamApi;
```

## Class Name

`TeamApi`

## Methods

* [Get Team](../../doc/controllers/team.md#get-team)
* [Post Merchant](../../doc/controllers/team.md#post-merchant)
* [Put Merchant](../../doc/controllers/team.md#put-merchant)
* [Get Team Gateways](../../doc/controllers/team.md#get-team-gateways)
* [Get Mobile Reader Info](../../doc/controllers/team.md#get-mobile-reader-info)
* [Clone Merchant Team](../../doc/controllers/team.md#clone-merchant-team)
* [Put Notify Email](../../doc/controllers/team.md#put-notify-email)


# Get Team

```csharp
GetTeamAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type object.

## Example Usage

```csharp
try
{
    ApiResponse<object> result = await teamApi.GetTeamAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Merchant

```csharp
PostMerchantAsync(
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
    ApiResponse<object> result = await teamApi.PostMerchantAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Merchant

```csharp
PutMerchantAsync(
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
    ApiResponse<object> result = await teamApi.PutMerchantAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Team Gateways

```csharp
GetTeamGatewaysAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type object.

## Example Usage

```csharp
try
{
    ApiResponse<object> result = await teamApi.GetTeamGatewaysAsync();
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


# Get Mobile Reader Info

```csharp
GetMobileReaderInfoAsync()
```

## Response Type

`Task`

## Example Usage

```csharp
try
{
    await teamApi.GetMobileReaderInfoAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Clone Merchant Team

```csharp
CloneMerchantTeamAsync(
    Guid merchantId,
    object body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `Guid` | Template, Required | - |
| `body` | `object` | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid merchantId = new Guid("c037467a-154e-4398-adb3-08b3a1d7fc24");
try
{
    await teamApi.CloneMerchantTeamAsync(merchantId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Notify Email

```csharp
PutNotifyEmailAsync(
    string notificationType,
    Models.PutNotifyEmailRequestBodyJson body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `notificationType` | `string` | Template, Required | - |
| `body` | [`PutNotifyEmailRequestBodyJson`](../../doc/models/put-notify-email-request-body-json.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
string notificationType = "string";
PutNotifyEmailRequestBodyJson body = new PutNotifyEmailRequestBodyJson
{
    Email = "user@example.com",
};

try
{
    await teamApi.PutNotifyEmailAsync(
        notificationType,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

