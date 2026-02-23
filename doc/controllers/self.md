# Self

Current authenticated user operations

```csharp
SelfApi selfApi = client.SelfApi;
```

## Class Name

`SelfApi`

## Methods

* [Get Self Root](../../doc/controllers/self.md#get-self-root)
* [Get Self](../../doc/controllers/self.md#get-self)
* [Put Self User](../../doc/controllers/self.md#put-self-user)
* [Get Self List](../../doc/controllers/self.md#get-self-list)
* [Put Resend Email Verification](../../doc/controllers/self.md#put-resend-email-verification)
* [Put Acknowledgment](../../doc/controllers/self.md#put-acknowledgment)
* [Put Set Default Merchant](../../doc/controllers/self.md#put-set-default-merchant)
* [Put Self Merchant Option](../../doc/controllers/self.md#put-self-merchant-option)
* [Get Fee Statement Messages](../../doc/controllers/self.md#get-fee-statement-messages)
* [Get Saasquatch Token](../../doc/controllers/self.md#get-saasquatch-token)


# Get Self Root

```csharp
GetSelfRootAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type object.

## Example Usage

```csharp
try
{
    ApiResponse<object> result = await selfApi.GetSelfRootAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized - Invalid or missing authentication token | `ApiException` |


# Get Self

```csharp
GetSelfAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type object.

## Example Usage

```csharp
try
{
    ApiResponse<object> result = await selfApi.GetSelfAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 401 | Unauthorized - Invalid or missing authentication token | `ApiException` |


# Put Self User

```csharp
PutSelfUserAsync(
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
    ApiResponse<object> result = await selfApi.PutSelfUserAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Self List

```csharp
GetSelfListAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type object.

## Example Usage

```csharp
try
{
    ApiResponse<object> result = await selfApi.GetSelfListAsync();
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


# Put Resend Email Verification

```csharp
PutResendEmailVerificationAsync()
```

## Response Type

`Task`

## Example Usage

```csharp
try
{
    await selfApi.PutResendEmailVerificationAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Acknowledgment

```csharp
PutAcknowledgmentAsync(
    string key)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `key` | `string` | Template, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
string key = "string";
try
{
    await selfApi.PutAcknowledgmentAsync(key);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Set Default Merchant

```csharp
PutSetDefaultMerchantAsync(
    Models.PutSetDefaultMerchantRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PutSetDefaultMerchantRequestBodyJson`](../../doc/models/put-set-default-merchant-request-body-json.md) | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
PutSetDefaultMerchantRequestBodyJson body = new PutSetDefaultMerchantRequestBodyJson
{
    MerchantId = new Guid("195b4ff0-2c81-45b0-b052-698ee00a5291"),
};

try
{
    await selfApi.PutSetDefaultMerchantAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Self Merchant Option

```csharp
PutSelfMerchantOptionAsync(
    string option,
    object body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `option` | `string` | Template, Required | - |
| `body` | `object` | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
string option = "string";
try
{
    await selfApi.PutSelfMerchantOptionAsync(option);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Fee Statement Messages

```csharp
GetFeeStatementMessagesAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type object.

## Example Usage

```csharp
try
{
    ApiResponse<object> result = await selfApi.GetFeeStatementMessagesAsync();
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


# Get Saasquatch Token

```csharp
GetSaasquatchTokenAsync()
```

## Response Type

`Task`

## Example Usage

```csharp
try
{
    await selfApi.GetSaasquatchTokenAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

