# Credit

Credit operations

```csharp
CreditApi creditApi = client.CreditApi;
```

## Class Name

`CreditApi`


# Post Credit

```csharp
PostCreditAsync(
    Models.PostCreditRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PostCreditRequestBodyJson`](../../doc/models/post-credit-request-body-json.md) | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
PostCreditRequestBodyJson body = new PostCreditRequestBodyJson
{
    PaymentMethodId = new Guid("c00a2852-cac9-48b2-ac7f-7a22243caae6"),
    Total = 50,
    Meta = ApiHelper.JsonDeserialize<object>("{}"),
};

try
{
    await creditApi.PostCreditAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

