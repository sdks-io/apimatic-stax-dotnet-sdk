# Hello Sign

HelloSign e-signature integration

```csharp
HelloSignApi helloSignApi = client.HelloSignApi;
```

## Class Name

`HelloSignApi`

## Methods

* [Post Hello Sign Send Email](../../doc/controllers/hello-sign.md#post-hello-sign-send-email)
* [Get Hello Sign Templates](../../doc/controllers/hello-sign.md#get-hello-sign-templates)
* [Get Hello Sign Template](../../doc/controllers/hello-sign.md#get-hello-sign-template)
* [Post Hello Sign Signature Url](../../doc/controllers/hello-sign.md#post-hello-sign-signature-url)
* [Get Hello Sign Signatures](../../doc/controllers/hello-sign.md#get-hello-sign-signatures)


# Post Hello Sign Send Email

```csharp
PostHelloSignSendEmailAsync(
    object body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `object` | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
try
{
    await helloSignApi.PostHelloSignSendEmailAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Hello Sign Templates

```csharp
GetHelloSignTemplatesAsync()
```

## Response Type

`Task`

## Example Usage

```csharp
try
{
    await helloSignApi.GetHelloSignTemplatesAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Hello Sign Template

```csharp
GetHelloSignTemplateAsync(
    string templateId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `templateId` | `string` | Template, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
string templateId = "string";
try
{
    await helloSignApi.GetHelloSignTemplateAsync(templateId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Hello Sign Signature Url

```csharp
PostHelloSignSignatureUrlAsync(
    string templateId,
    object body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `templateId` | `string` | Template, Required | - |
| `body` | `object` | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
string templateId = "string";
try
{
    await helloSignApi.PostHelloSignSignatureUrlAsync(templateId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Hello Sign Signatures

```csharp
GetHelloSignSignaturesAsync(
    Guid merchantId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `Guid` | Template, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid merchantId = new Guid("27b43713-39b9-41d7-93cf-d5919bd75de9");
try
{
    await helloSignApi.GetHelloSignSignaturesAsync(merchantId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

