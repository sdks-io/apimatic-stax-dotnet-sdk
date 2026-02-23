# Merchant Admin

```csharp
MerchantAdminApi merchantAdminApi = client.MerchantAdminApi;
```

## Class Name

`MerchantAdminApi`

## Methods

* [Admin Get Merchants](../../doc/controllers/merchant-admin.md#admin-get-merchants)
* [Admin Post Merchant](../../doc/controllers/merchant-admin.md#admin-post-merchant)
* [Admin Get Merchant](../../doc/controllers/merchant-admin.md#admin-get-merchant)
* [Admin Put Merchant](../../doc/controllers/merchant-admin.md#admin-put-merchant)
* [Admin Delete Merchant](../../doc/controllers/merchant-admin.md#admin-delete-merchant)
* [Post Unassume Merchant](../../doc/controllers/merchant-admin.md#post-unassume-merchant)
* [Post Assume Merchant](../../doc/controllers/merchant-admin.md#post-assume-merchant)
* [Send Merchant Welcome](../../doc/controllers/merchant-admin.md#send-merchant-welcome)
* [Send Merchant ACH Rejection](../../doc/controllers/merchant-admin.md#send-merchant-ach-rejection)
* [Get Merchant Users](../../doc/controllers/merchant-admin.md#get-merchant-users)
* [Post Attach User](../../doc/controllers/merchant-admin.md#post-attach-user)
* [Put Attach User](../../doc/controllers/merchant-admin.md#put-attach-user)
* [Delete Unattach User](../../doc/controllers/merchant-admin.md#delete-unattach-user)
* [Admin Put User Merchant Option](../../doc/controllers/merchant-admin.md#admin-put-user-merchant-option)
* [Delete All Scheduled Invoices](../../doc/controllers/merchant-admin.md#delete-all-scheduled-invoices)


# Admin Get Merchants

```csharp
AdminGetMerchantsAsync()
```

## Response Type

`Task`

## Example Usage

```csharp
try
{
    await merchantAdminApi.AdminGetMerchantsAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Admin Post Merchant

```csharp
AdminPostMerchantAsync(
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
    await merchantAdminApi.AdminPostMerchantAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Admin Get Merchant

```csharp
AdminGetMerchantAsync(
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
Guid merchantId = new Guid("272ca3e7-f600-4565-866d-6d86abc3134b");
try
{
    await merchantAdminApi.AdminGetMerchantAsync(merchantId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Admin Put Merchant

```csharp
AdminPutMerchantAsync(
    Guid merchantId,
    object body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `Guid` | Template, Required | - |
| `body` | `object` | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid merchantId = new Guid("d5bd3583-c466-4920-bc29-d9a79add866e");
try
{
    await merchantAdminApi.AdminPutMerchantAsync(merchantId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Admin Delete Merchant

```csharp
AdminDeleteMerchantAsync(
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
Guid merchantId = new Guid("8e0a07c0-8d1c-4983-bb5f-312d2a13e573");
try
{
    await merchantAdminApi.AdminDeleteMerchantAsync(merchantId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Unassume Merchant

```csharp
PostUnassumeMerchantAsync()
```

## Response Type

`Task`

## Example Usage

```csharp
try
{
    await merchantAdminApi.PostUnassumeMerchantAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Assume Merchant

```csharp
PostAssumeMerchantAsync(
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
Guid merchantId = new Guid("0a2bbe76-d32e-45a4-ac7b-c3be73c5c48a");
try
{
    await merchantAdminApi.PostAssumeMerchantAsync(merchantId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Send Merchant Welcome

```csharp
SendMerchantWelcomeAsync(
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
Guid merchantId = new Guid("e73074cc-d032-4741-866b-f74884d5bf83");
try
{
    await merchantAdminApi.SendMerchantWelcomeAsync(merchantId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Send Merchant ACH Rejection

```csharp
SendMerchantAchRejectionAsync(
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
Guid merchantId = new Guid("eb8ed02e-8702-4a41-b49a-e8e2e12292f6");
try
{
    await merchantAdminApi.SendMerchantAchRejectionAsync(merchantId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Merchant Users

```csharp
GetMerchantUsersAsync(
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
Guid merchantId = new Guid("330f952b-52d1-428a-bab9-80327fdaa913");
try
{
    await merchantAdminApi.GetMerchantUsersAsync(merchantId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Attach User

```csharp
PostAttachUserAsync(
    Guid merchantId,
    Guid id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `Guid` | Template, Required | - |
| `id` | `Guid` | Template, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid merchantId = new Guid("d0ef00bb-77de-459a-9138-e5755e06e39b");
Guid id = new Guid("5a240a2d-ed9b-443a-ab39-8666de63e8b9");
try
{
    await merchantAdminApi.PostAttachUserAsync(
        merchantId,
        id
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Attach User

```csharp
PutAttachUserAsync(
    Guid merchantId,
    Guid id,
    object body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `Guid` | Template, Required | - |
| `id` | `Guid` | Template, Required | - |
| `body` | `object` | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid merchantId = new Guid("ae192046-cdca-4dc8-8af9-9da2031a4057");
Guid id = new Guid("1901ef23-b035-43ec-bb7c-a5db17827257");
try
{
    await merchantAdminApi.PutAttachUserAsync(
        merchantId,
        id
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Delete Unattach User

```csharp
DeleteUnattachUserAsync(
    Guid merchantId,
    Guid id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `Guid` | Template, Required | - |
| `id` | `Guid` | Template, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid merchantId = new Guid("8d206040-53d4-4e2c-b5cd-439b445b8500");
Guid id = new Guid("32f93731-3052-4771-abc0-a087b7f4bfce");
try
{
    await merchantAdminApi.DeleteUnattachUserAsync(
        merchantId,
        id
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Admin Put User Merchant Option

```csharp
AdminPutUserMerchantOptionAsync(
    Guid merchantId,
    Guid id,
    string option)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `Guid` | Template, Required | - |
| `id` | `Guid` | Template, Required | - |
| `option` | `string` | Template, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid merchantId = new Guid("1781409f-287d-45d9-af5d-08708d0da58a");
Guid id = new Guid("bc260bdc-3e15-4c3d-abbd-bdba7df8dc6b");
string option = "string";
try
{
    await merchantAdminApi.AdminPutUserMerchantOptionAsync(
        merchantId,
        id,
        option
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Delete All Scheduled Invoices

```csharp
DeleteAllScheduledInvoicesAsync(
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
Guid merchantId = new Guid("8e0a07c0-8d1c-4983-bb5f-312d2a13e573");
try
{
    await merchantAdminApi.DeleteAllScheduledInvoicesAsync(merchantId);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

