# Invoice

Invoice management

```csharp
InvoiceApi invoiceApi = client.InvoiceApi;
```

## Class Name

`InvoiceApi`

## Methods

* [Get Invoices](../../doc/controllers/invoice.md#get-invoices)
* [Post Invoice](../../doc/controllers/invoice.md#post-invoice)
* [Get Invoice](../../doc/controllers/invoice.md#get-invoice)
* [Put Invoice](../../doc/controllers/invoice.md#put-invoice)
* [Delete Invoice](../../doc/controllers/invoice.md#delete-invoice)
* [Put Send Invoice](../../doc/controllers/invoice.md#put-send-invoice)
* [Put Send Invoice Bulk](../../doc/controllers/invoice.md#put-send-invoice-bulk)
* [Put Test Attachment](../../doc/controllers/invoice.md#put-test-attachment)
* [Post Send Later](../../doc/controllers/invoice.md#post-send-later)
* [Post Invoice Payment](../../doc/controllers/invoice.md#post-invoice-payment)
* [Post Invoice Manual Payment](../../doc/controllers/invoice.md#post-invoice-manual-payment)


# Get Invoices

```csharp
GetInvoicesAsync(
    int? page = null,
    int? perPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | `int?` | Query, Optional | Page number for pagination |
| `perPage` | `int?` | Query, Optional | Number of items per page |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type object.

## Example Usage

```csharp
int? page = 1;
int? perPage = 10;
try
{
    ApiResponse<object> result = await invoiceApi.GetInvoicesAsync(
        page,
        perPage
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Invoice

```csharp
PostInvoiceAsync(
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
    ApiResponse<object> result = await invoiceApi.PostInvoiceAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Invoice

```csharp
GetInvoiceAsync(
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
Guid id = new Guid("81151595-7c10-4299-be43-7704793ef793");
try
{
    ApiResponse<object> result = await invoiceApi.GetInvoiceAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Invoice

```csharp
PutInvoiceAsync(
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
Guid id = new Guid("c9a88204-db77-49b2-8c2c-f889023c6f8d");
object body = ApiHelper.JsonDeserialize<object>("{\"key1\":\"val1\",\"key2\":\"val2\"}");
try
{
    await invoiceApi.PutInvoiceAsync(
        id,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Delete Invoice

```csharp
DeleteInvoiceAsync(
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
Guid id = new Guid("40e95c07-2473-4600-ad82-f3b3b8cd53a7");
try
{
    await invoiceApi.DeleteInvoiceAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Send Invoice

```csharp
PutSendInvoiceAsync(
    Guid id,
    Models.PutSendInvoiceMethod method)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |
| `method` | [`PutSendInvoiceMethod`](../../doc/models/put-send-invoice-method.md) | Template, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("3986a8a3-de88-4639-a4df-b23909a8328e");
PutSendInvoiceMethod method = PutSendInvoiceMethod.Email;
try
{
    await invoiceApi.PutSendInvoiceAsync(
        id,
        method
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Send Invoice Bulk

```csharp
PutSendInvoiceBulkAsync(
    Models.PutSendInvoiceBulkMethod method,
    Models.PutSendInvoiceBulkRequestBodyJson body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `method` | [`PutSendInvoiceBulkMethod`](../../doc/models/put-send-invoice-bulk-method.md) | Template, Required | - |
| `body` | [`PutSendInvoiceBulkRequestBodyJson`](../../doc/models/put-send-invoice-bulk-request-body-json.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
PutSendInvoiceBulkMethod method = PutSendInvoiceBulkMethod.Email;
PutSendInvoiceBulkRequestBodyJson body = new PutSendInvoiceBulkRequestBodyJson
{
    InvoiceIds = new List<Guid>
    {
        new Guid("b2306869-442a-421c-8b1e-87e1077724fe"),
    },
};

try
{
    await invoiceApi.PutSendInvoiceBulkAsync(
        method,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Test Attachment

```csharp
PutTestAttachmentAsync(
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
Guid id = new Guid("40b10596-acc0-4112-a792-6ee66a974760");
try
{
    await invoiceApi.PutTestAttachmentAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Send Later

```csharp
PostSendLaterAsync(
    Guid id,
    Models.PostSendLaterMethod method,
    Models.PostSendLaterRequestBodyJson body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |
| `method` | [`PostSendLaterMethod`](../../doc/models/post-send-later-method.md) | Template, Required | - |
| `body` | [`PostSendLaterRequestBodyJson`](../../doc/models/post-send-later-request-body-json.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("8c4fc874-5b49-48f1-b281-9a32d6c6fe1f");
PostSendLaterMethod method = PostSendLaterMethod.Email;
PostSendLaterRequestBodyJson body = new PostSendLaterRequestBodyJson
{
    SendAt = DateTime.ParseExact("2026-02-19T11:30:08.0367268Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind),
};

try
{
    await invoiceApi.PostSendLaterAsync(
        id,
        method,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Invoice Payment

```csharp
PostInvoicePaymentAsync(
    Guid id,
    Models.PostInvoicePaymentRequestBodyJson body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |
| `body` | [`PostInvoicePaymentRequestBodyJson`](../../doc/models/post-invoice-payment-request-body-json.md) | Body, Required | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("d2bd0f69-cfbc-46b4-b6ca-7437a6b397aa");
PostInvoicePaymentRequestBodyJson body = new PostInvoicePaymentRequestBodyJson
{
    PaymentMethodId = new Guid("00aa237f-4511-4727-b657-6f13f8497a82"),
    ApplyBalance = true,
};

try
{
    await invoiceApi.PostInvoicePaymentAsync(
        id,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Invoice Manual Payment

```csharp
PostInvoiceManualPaymentAsync(
    Guid id,
    Models.PostInvoiceManualPaymentMethod method,
    Models.PostInvoiceManualPaymentRequestBodyJson body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |
| `method` | [`PostInvoiceManualPaymentMethod`](../../doc/models/post-invoice-manual-payment-method.md) | Template, Required | - |
| `body` | [`PostInvoiceManualPaymentRequestBodyJson`](../../doc/models/post-invoice-manual-payment-request-body-json.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("2ece5d32-0d05-473b-b017-8ab6354a7515");
PostInvoiceManualPaymentMethod method = PostInvoiceManualPaymentMethod.Cash;
PostInvoiceManualPaymentRequestBodyJson body = new PostInvoiceManualPaymentRequestBodyJson
{
    Total = 50,
};

try
{
    await invoiceApi.PostInvoiceManualPaymentAsync(
        id,
        method,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

