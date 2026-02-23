# Customer

Customer management

```csharp
CustomerApi customerApi = client.CustomerApi;
```

## Class Name

`CustomerApi`

## Methods

* [Get Customers](../../doc/controllers/customer.md#get-customers)
* [Post Customer](../../doc/controllers/customer.md#post-customer)
* [Delete Customer Bulk](../../doc/controllers/customer.md#delete-customer-bulk)
* [Put Restore Customer Bulk](../../doc/controllers/customer.md#put-restore-customer-bulk)
* [Post Find or Create Customer](../../doc/controllers/customer.md#post-find-or-create-customer)
* [Get Customer](../../doc/controllers/customer.md#get-customer)
* [Put Customer](../../doc/controllers/customer.md#put-customer)
* [Delete Customer](../../doc/controllers/customer.md#delete-customer)
* [Put Restore Customer](../../doc/controllers/customer.md#put-restore-customer)
* [Get Customer Files](../../doc/controllers/customer.md#get-customer-files)
* [Get Customer Payment Methods](../../doc/controllers/customer.md#get-customer-payment-methods)
* [Merge Customer](../../doc/controllers/customer.md#merge-customer)
* [Merge Duplicate Customers](../../doc/controllers/customer.md#merge-duplicate-customers)
* [Unmerge Customer](../../doc/controllers/customer.md#unmerge-customer)


# Get Customers

```csharp
GetCustomersAsync(
    int? page = null,
    int? perPage = null,
    string keywords = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | `int?` | Query, Optional | Page number for pagination |
| `perPage` | `int?` | Query, Optional | Number of items per page |
| `keywords` | `string` | Query, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type object.

## Example Usage

```csharp
int? page = 1;
int? perPage = 10;
string keywords = "string";
try
{
    ApiResponse<object> result = await customerApi.GetCustomersAsync(
        page,
        perPage,
        keywords
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Customer

```csharp
PostCustomerAsync(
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
    ApiResponse<object> result = await customerApi.PostCustomerAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Delete Customer Bulk

```csharp
DeleteCustomerBulkAsync(
    Models.DeleteCustomerBulkRequestBodyJson body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`DeleteCustomerBulkRequestBodyJson`](../../doc/models/delete-customer-bulk-request-body-json.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
DeleteCustomerBulkRequestBodyJson body = new DeleteCustomerBulkRequestBodyJson
{
    Ids = new List<Guid>
    {
        new Guid("f48f0a02-1cad-4651-8ae4-6c707231f0f3"),
    },
};

try
{
    await customerApi.DeleteCustomerBulkAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Restore Customer Bulk

```csharp
PutRestoreCustomerBulkAsync(
    Models.PutRestoreCustomerBulkRequestBodyJson body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PutRestoreCustomerBulkRequestBodyJson`](../../doc/models/put-restore-customer-bulk-request-body-json.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
PutRestoreCustomerBulkRequestBodyJson body = new PutRestoreCustomerBulkRequestBodyJson
{
    Ids = new List<Guid>
    {
        new Guid("162e114c-e700-4bf6-a82b-e896e9189445"),
    },
};

try
{
    await customerApi.PutRestoreCustomerBulkAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Find or Create Customer

```csharp
PostFindOrCreateCustomerAsync(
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
    ApiResponse<object> result = await customerApi.PostFindOrCreateCustomerAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Customer

```csharp
GetCustomerAsync(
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
Guid id = new Guid("de697049-1950-40ea-993c-a20f21630e23");
try
{
    ApiResponse<object> result = await customerApi.GetCustomerAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Customer

```csharp
PutCustomerAsync(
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
Guid id = new Guid("aafc5822-62f4-437a-9d61-ce48b0ea0bb4");
object body = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}");
try
{
    await customerApi.PutCustomerAsync(
        id,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Delete Customer

```csharp
DeleteCustomerAsync(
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
Guid id = new Guid("6b8eccd0-436a-4ccb-8f43-910bd91c71bf");
try
{
    await customerApi.DeleteCustomerAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Restore Customer

```csharp
PutRestoreCustomerAsync(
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
Guid id = new Guid("d03da812-92f2-4a62-ba2f-dc23cdada558");
try
{
    await customerApi.PutRestoreCustomerAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Customer Files

```csharp
GetCustomerFilesAsync(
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
Guid id = new Guid("c267a245-f412-48aa-b7e7-2245a9f5496e");
try
{
    await customerApi.GetCustomerFilesAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Customer Payment Methods

```csharp
GetCustomerPaymentMethodsAsync(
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
Guid id = new Guid("66a8212b-ce68-420d-a961-0f845c6a7607");
try
{
    ApiResponse<object> result = await customerApi.GetCustomerPaymentMethodsAsync(id);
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


# Merge Customer

```csharp
MergeCustomerAsync(
    Guid id,
    Models.MergeCustomerRequestBodyJson body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |
| `body` | [`MergeCustomerRequestBodyJson`](../../doc/models/merge-customer-request-body-json.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("baebe10b-4bac-4358-8ab1-c86f8e5a79fb");
MergeCustomerRequestBodyJson body = new MergeCustomerRequestBodyJson
{
    Duplicates = new List<Guid>
    {
        new Guid("7d29292f-b705-4d68-91ef-f85dc49a187b"),
    },
};

try
{
    await customerApi.MergeCustomerAsync(
        id,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Merge Duplicate Customers

```csharp
MergeDuplicateCustomersAsync(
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
Guid id = new Guid("be5c8e68-449d-46ee-890e-138a4f77e22d");
try
{
    await customerApi.MergeDuplicateCustomersAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Unmerge Customer

```csharp
UnmergeCustomerAsync(
    Guid id,
    Guid mergeId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |
| `mergeId` | `Guid` | Template, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("385d5325-aadd-4a9f-b31b-2a90af8e5880");
Guid mergeId = new Guid("bc0f1577-71e0-4199-8f94-2637605e3bf0");
try
{
    await customerApi.UnmergeCustomerAsync(
        id,
        mergeId
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

