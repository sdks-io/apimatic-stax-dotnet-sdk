# Cache

```csharp
CacheApi cacheApi = client.CacheApi;
```

## Class Name

`CacheApi`


# Post Cache Test

```csharp
PostCacheTestAsync(
    Models.PostCacheTestRequestBodyJson body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PostCacheTestRequestBodyJson`](../../doc/models/post-cache-test-request-body-json.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
PostCacheTestRequestBodyJson body = new PostCacheTestRequestBodyJson
{
    Key = "string",
};

try
{
    await cacheApi.PostCacheTestAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

