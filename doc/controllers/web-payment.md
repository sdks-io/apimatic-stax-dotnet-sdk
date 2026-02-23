# Web Payment

```csharp
WebPaymentApi webPaymentApi = client.WebPaymentApi;
```

## Class Name

`WebPaymentApi`


# Post Web Payment Transaction

```csharp
PostWebPaymentTransactionAsync(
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
    await webPaymentApi.PostWebPaymentTransactionAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

