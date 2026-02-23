# Payment Method

```csharp
PaymentMethodApi paymentMethodApi = client.PaymentMethodApi;
```

## Class Name

`PaymentMethodApi`

## Methods

* [Get Payment Methods](../../doc/controllers/payment-method.md#get-payment-methods)
* [Post Payment Method](../../doc/controllers/payment-method.md#post-payment-method)
* [Post Payment Method Token](../../doc/controllers/payment-method.md#post-payment-method-token)
* [Get Payment Method](../../doc/controllers/payment-method.md#get-payment-method)
* [Put Payment Method](../../doc/controllers/payment-method.md#put-payment-method)
* [Delete Payment Method](../../doc/controllers/payment-method.md#delete-payment-method)


# Get Payment Methods

```csharp
GetPaymentMethodsAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type object.

## Example Usage

```csharp
try
{
    ApiResponse<object> result = await paymentMethodApi.GetPaymentMethodsAsync();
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


# Post Payment Method

```csharp
PostPaymentMethodAsync(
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
    ApiResponse<object> result = await paymentMethodApi.PostPaymentMethodAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Payment Method Token

```csharp
PostPaymentMethodTokenAsync(
    Models.PostPaymentMethodTokenRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PostPaymentMethodTokenRequestBodyJson`](../../doc/models/post-payment-method-token-request-body-json.md) | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
PostPaymentMethodTokenRequestBodyJson body = new PostPaymentMethodTokenRequestBodyJson
{
    Token = "string",
    CustomerId = new Guid("4d607326-71f7-4c23-b1ef-9856a6d63d5e"),
};

try
{
    await paymentMethodApi.PostPaymentMethodTokenAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Payment Method

```csharp
GetPaymentMethodAsync(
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
Guid id = new Guid("459dfb57-76e9-48d7-825d-880e0f366839");
try
{
    ApiResponse<object> result = await paymentMethodApi.GetPaymentMethodAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Payment Method

```csharp
PutPaymentMethodAsync(
    Guid id,
    object body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |
| `body` | `object` | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("443bed5d-301a-4a0e-b36a-a5ebf8845396");
try
{
    await paymentMethodApi.PutPaymentMethodAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Delete Payment Method

```csharp
DeletePaymentMethodAsync(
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
Guid id = new Guid("5aeea92a-1645-4fd1-8e7b-f7c2be31545d");
try
{
    await paymentMethodApi.DeletePaymentMethodAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

