# Sandbox

```csharp
SandboxApi sandboxApi = client.SandboxApi;
```

## Class Name

`SandboxApi`

## Methods

* [Post Quick Demo](../../doc/controllers/sandbox.md#post-quick-demo)
* [Post Sandbox](../../doc/controllers/sandbox.md#post-sandbox)


# Post Quick Demo

```csharp
PostQuickDemoAsync(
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
    await sandboxApi.PostQuickDemoAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Sandbox

```csharp
PostSandboxAsync(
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
    await sandboxApi.PostSandboxAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

