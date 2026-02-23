# Integration

Third-party integration management

```csharp
IntegrationApi integrationApi = client.IntegrationApi;
```

## Class Name

`IntegrationApi`

## Methods

* [Get Integrations](../../doc/controllers/integration.md#get-integrations)
* [Get Integration](../../doc/controllers/integration.md#get-integration)
* [Put Verify Integration Token](../../doc/controllers/integration.md#put-verify-integration-token)
* [Delete Integration](../../doc/controllers/integration.md#delete-integration)
* [Post Integration Action](../../doc/controllers/integration.md#post-integration-action)


# Get Integrations

```csharp
GetIntegrationsAsync()
```

## Response Type

`Task`

## Example Usage

```csharp
try
{
    await integrationApi.GetIntegrationsAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Integration

```csharp
GetIntegrationAsync(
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
Guid id = new Guid("41c344b6-bc2e-4092-a678-a1a8409a5c3d");
try
{
    await integrationApi.GetIntegrationAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Verify Integration Token

```csharp
PutVerifyIntegrationTokenAsync(
    Guid id,
    Models.PutVerifyIntegrationTokenRequestBodyJson body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |
| `body` | [`PutVerifyIntegrationTokenRequestBodyJson`](../../doc/models/put-verify-integration-token-request-body-json.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("1d629d0a-761e-47be-9c95-b3b05359a005");
PutVerifyIntegrationTokenRequestBodyJson body = new PutVerifyIntegrationTokenRequestBodyJson
{
    Token = "string",
};

try
{
    await integrationApi.PutVerifyIntegrationTokenAsync(
        id,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Delete Integration

```csharp
DeleteIntegrationAsync(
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
Guid id = new Guid("c5037cf1-72f1-43e3-8760-2b3d9eca01d9");
try
{
    await integrationApi.DeleteIntegrationAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Integration Action

```csharp
PostIntegrationActionAsync(
    Guid id,
    string action,
    object body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |
| `action` | `string` | Template, Required | - |
| `body` | `object` | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("fc3ca542-6b3b-41df-8926-c69ebb1332bb");
string action = "string";
try
{
    await integrationApi.PostIntegrationActionAsync(
        id,
        action
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

