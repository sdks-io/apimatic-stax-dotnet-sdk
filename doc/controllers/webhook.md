# Webhook

Webhook management

```csharp
WebhookApi webhookApi = client.WebhookApi;
```

## Class Name

`WebhookApi`

## Methods

* [Get Webhooks](../../doc/controllers/webhook.md#get-webhooks)
* [Post Webhook](../../doc/controllers/webhook.md#post-webhook)
* [Get Webhook List](../../doc/controllers/webhook.md#get-webhook-list)
* [Get Webhook](../../doc/controllers/webhook.md#get-webhook)
* [Delete Webhook](../../doc/controllers/webhook.md#delete-webhook)


# Get Webhooks

```csharp
GetWebhooksAsync()
```

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type object.

## Example Usage

```csharp
try
{
    ApiResponse<object> result = await webhookApi.GetWebhooksAsync();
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


# Post Webhook

```csharp
PostWebhookAsync(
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
    ApiResponse<object> result = await webhookApi.PostWebhookAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Webhook List

```csharp
GetWebhookListAsync()
```

## Response Type

`Task`

## Example Usage

```csharp
try
{
    await webhookApi.GetWebhookListAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Webhook

```csharp
GetWebhookAsync(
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
Guid id = new Guid("3a301e36-8577-4eb9-bb91-e3b31701f469");
try
{
    ApiResponse<object> result = await webhookApi.GetWebhookAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Delete Webhook

```csharp
DeleteWebhookAsync(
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
Guid id = new Guid("ed84dd28-fc07-4a37-860d-0e4adf63d16d");
try
{
    await webhookApi.DeleteWebhookAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

