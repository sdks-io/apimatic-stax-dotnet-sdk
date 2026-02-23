# Item

Item/product catalog management

```csharp
ItemApi itemApi = client.ItemApi;
```

## Class Name

`ItemApi`

## Methods

* [Get Items](../../doc/controllers/item.md#get-items)
* [Post Item](../../doc/controllers/item.md#post-item)
* [Get Item Codes](../../doc/controllers/item.md#get-item-codes)
* [Get Item Categories](../../doc/controllers/item.md#get-item-categories)
* [Put Publish Bulk](../../doc/controllers/item.md#put-publish-bulk)
* [Put Unpublish Bulk](../../doc/controllers/item.md#put-unpublish-bulk)
* [Delete Item Bulk](../../doc/controllers/item.md#delete-item-bulk)
* [Get Item](../../doc/controllers/item.md#get-item)
* [Put Item](../../doc/controllers/item.md#put-item)
* [Delete Item](../../doc/controllers/item.md#delete-item)
* [Post Item Thumbnail](../../doc/controllers/item.md#post-item-thumbnail)
* [Put Item Increment](../../doc/controllers/item.md#put-item-increment)
* [Put Item Decrement](../../doc/controllers/item.md#put-item-decrement)


# Get Items

```csharp
GetItemsAsync(
    int? page = null,
    int? perPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | `int?` | Query, Optional | Page number for pagination |
| `perPage` | `int?` | Query, Optional | Number of items per page |

## Response Type

`Task`

## Example Usage

```csharp
int? page = 1;
int? perPage = 10;
try
{
    await itemApi.GetItemsAsync(
        page,
        perPage
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Item

```csharp
PostItemAsync(
    object body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | `object` | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
object body = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}");
try
{
    await itemApi.PostItemAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Item Codes

```csharp
GetItemCodesAsync()
```

## Response Type

`Task`

## Example Usage

```csharp
try
{
    await itemApi.GetItemCodesAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Item Categories

```csharp
GetItemCategoriesAsync()
```

## Response Type

`Task`

## Example Usage

```csharp
try
{
    await itemApi.GetItemCategoriesAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Publish Bulk

```csharp
PutPublishBulkAsync(
    Models.PutPublishBulkRequestBodyJson body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PutPublishBulkRequestBodyJson`](../../doc/models/put-publish-bulk-request-body-json.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
PutPublishBulkRequestBodyJson body = new PutPublishBulkRequestBodyJson
{
    Ids = new List<Guid>
    {
        new Guid("57c6352a-aabf-4ead-9f60-cf7df39abdc9"),
    },
};

try
{
    await itemApi.PutPublishBulkAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Unpublish Bulk

```csharp
PutUnpublishBulkAsync(
    Models.PutUnpublishBulkRequestBodyJson body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PutUnpublishBulkRequestBodyJson`](../../doc/models/put-unpublish-bulk-request-body-json.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
PutUnpublishBulkRequestBodyJson body = new PutUnpublishBulkRequestBodyJson
{
    Ids = new List<Guid>
    {
        new Guid("c6a05049-44fc-46ee-86ca-bb354bca4f45"),
    },
};

try
{
    await itemApi.PutUnpublishBulkAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Delete Item Bulk

```csharp
DeleteItemBulkAsync(
    Models.DeleteItemBulkRequestBodyJson body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`DeleteItemBulkRequestBodyJson`](../../doc/models/delete-item-bulk-request-body-json.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
DeleteItemBulkRequestBodyJson body = new DeleteItemBulkRequestBodyJson
{
    Ids = new List<Guid>
    {
        new Guid("1d75b6bb-9353-4237-89b1-4a1e1a93b40a"),
    },
};

try
{
    await itemApi.DeleteItemBulkAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Item

```csharp
GetItemAsync(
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
Guid id = new Guid("a81f05d3-2300-4479-af58-7c8f05fca455");
try
{
    await itemApi.GetItemAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Item

```csharp
PutItemAsync(
    Guid id,
    object body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |
| `body` | `object` | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("b354c5c3-2419-4765-b26e-fb96b9d45232");
object body = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}");
try
{
    await itemApi.PutItemAsync(
        id,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Delete Item

```csharp
DeleteItemAsync(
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
Guid id = new Guid("c55080d9-f2dd-4ccf-b48a-04c1ef52b877");
try
{
    await itemApi.DeleteItemAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Item Thumbnail

```csharp
PostItemThumbnailAsync(
    Guid id,
    FileStreamInfo file = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |
| `file` | `FileStreamInfo` | Form, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("d0cdc89e-8e50-4234-a04d-6ca438ca9611");
try
{
    await itemApi.PostItemThumbnailAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Item Increment

```csharp
PutItemIncrementAsync(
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
Guid id = new Guid("e63c2153-0e5d-45fa-8b4e-0c4bce5361b8");
try
{
    await itemApi.PutItemIncrementAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Item Decrement

```csharp
PutItemDecrementAsync(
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
Guid id = new Guid("985a2b2a-9f48-4a0c-b0d7-ba0cfad70faf");
try
{
    await itemApi.PutItemDecrementAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

