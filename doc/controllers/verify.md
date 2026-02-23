# Verify

Card verification

```csharp
VerifyApi verifyApi = client.VerifyApi;
```

## Class Name

`VerifyApi`

## Methods

* [Get Verifications](../../doc/controllers/verify.md#get-verifications)
* [Post Verification](../../doc/controllers/verify.md#post-verification)


# Get Verifications

```csharp
GetVerificationsAsync()
```

## Response Type

`Task`

## Example Usage

```csharp
try
{
    await verifyApi.GetVerificationsAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Verification

```csharp
PostVerificationAsync(
    Models.PostVerificationRequestBodyJson body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PostVerificationRequestBodyJson`](../../doc/models/post-verification-request-body-json.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
PostVerificationRequestBodyJson body = new PostVerificationRequestBodyJson
{
    PaymentMethodId = new Guid("3a64f5ce-e2f7-4809-991e-45ac6e95e0ab"),
};

try
{
    await verifyApi.PostVerificationAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

