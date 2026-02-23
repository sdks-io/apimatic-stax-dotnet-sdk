# Terminal

Terminal signature operations

```csharp
TerminalApi terminalApi = client.TerminalApi;
```

## Class Name

`TerminalApi`

## Methods

* [Post Terminal Signature](../../doc/controllers/terminal.md#post-terminal-signature)
* [Get Terminal Signature](../../doc/controllers/terminal.md#get-terminal-signature)
* [Put Terminal Signature](../../doc/controllers/terminal.md#put-terminal-signature)


# Post Terminal Signature

```csharp
PostTerminalSignatureAsync(
    Models.PostTerminalSignatureRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PostTerminalSignatureRequestBodyJson`](../../doc/models/post-terminal-signature-request-body-json.md) | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
PostTerminalSignatureRequestBodyJson body = new PostTerminalSignatureRequestBodyJson
{
    Signature = "string",
    TransactionId = new Guid("2b27b12d-62c9-4de8-837c-b2d3152f887b"),
};

try
{
    await terminalApi.PostTerminalSignatureAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Terminal Signature

```csharp
GetTerminalSignatureAsync(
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
Guid id = new Guid("fb540612-06e6-42d6-ad42-ace30430040e");
try
{
    await terminalApi.GetTerminalSignatureAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Terminal Signature

```csharp
PutTerminalSignatureAsync(
    Guid id,
    Models.PutTerminalSignatureRequestBodyJson body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |
| `body` | [`PutTerminalSignatureRequestBodyJson`](../../doc/models/put-terminal-signature-request-body-json.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("e185fda8-bda6-444c-8345-b9916317daed");
PutTerminalSignatureRequestBodyJson body = new PutTerminalSignatureRequestBodyJson
{
    Signature = "string",
};

try
{
    await terminalApi.PutTerminalSignatureAsync(
        id,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

