# Charge

One-time charge operations

```csharp
ChargeApi chargeApi = client.ChargeApi;
```

## Class Name

`ChargeApi`


# Post Charge

```csharp
PostChargeAsync(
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
    ApiResponse<object> result = await chargeApi.PostChargeAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

