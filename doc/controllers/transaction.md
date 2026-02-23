# Transaction

Transaction processing and management

```csharp
TransactionApi transactionApi = client.TransactionApi;
```

## Class Name

`TransactionApi`

## Methods

* [Get Transactions](../../doc/controllers/transaction.md#get-transactions)
* [Post Transaction](../../doc/controllers/transaction.md#post-transaction)
* [Get Transaction](../../doc/controllers/transaction.md#get-transaction)
* [Put Transaction](../../doc/controllers/transaction.md#put-transaction)
* [Post Refund](../../doc/controllers/transaction.md#post-refund)
* [Post Void](../../doc/controllers/transaction.md#post-void)
* [Post Void or Refund](../../doc/controllers/transaction.md#post-void-or-refund)
* [Post Capture](../../doc/controllers/transaction.md#post-capture)
* [Get Related Transaction](../../doc/controllers/transaction.md#get-related-transaction)
* [Put Receipt](../../doc/controllers/transaction.md#put-receipt)
* [Post Receipt](../../doc/controllers/transaction.md#post-receipt)
* [Put Email Receipt](../../doc/controllers/transaction.md#put-email-receipt)
* [Post Email Receipt](../../doc/controllers/transaction.md#post-email-receipt)
* [Put Sms Receipt](../../doc/controllers/transaction.md#put-sms-receipt)
* [Post Sms Receipt](../../doc/controllers/transaction.md#post-sms-receipt)
* [Put Receipt Bulk Method](../../doc/controllers/transaction.md#put-receipt-bulk-method)
* [Put Receipt Bulk](../../doc/controllers/transaction.md#put-receipt-bulk)
* [Post Transaction Log](../../doc/controllers/transaction.md#post-transaction-log)
* [Get Transaction Funding](../../doc/controllers/transaction.md#get-transaction-funding)


# Get Transactions

```csharp
GetTransactionsAsync(
    int? page = null,
    int? perPage = null,
    string keywords = null,
    DateTime? startDate = null,
    DateTime? endDate = null,
    string type = null,
    bool? success = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | `int?` | Query, Optional | Page number for pagination |
| `perPage` | `int?` | Query, Optional | Number of items per page |
| `keywords` | `string` | Query, Optional | - |
| `startDate` | `DateTime?` | Query, Optional | - |
| `endDate` | `DateTime?` | Query, Optional | - |
| `type` | `string` | Query, Optional | - |
| `success` | `bool?` | Query, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type object.

## Example Usage

```csharp
int? page = 1;
int? perPage = 10;
string keywords = "string";
DateTime? startDate = DateTime.Parse("2026-02-19");
DateTime? endDate = DateTime.Parse("2026-02-19");
string type = "string";
bool? success = true;
try
{
    ApiResponse<object> result = await transactionApi.GetTransactionsAsync(
        page,
        perPage,
        keywords,
        startDate,
        endDate,
        type,
        success
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Transaction

```csharp
PostTransactionAsync(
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
    ApiResponse<object> result = await transactionApi.PostTransactionAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Transaction

```csharp
GetTransactionAsync(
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
Guid id = new Guid("9e5a6f9d-ae83-4f4b-b89e-e376a3b7d966");
try
{
    ApiResponse<object> result = await transactionApi.GetTransactionAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Transaction

```csharp
PutTransactionAsync(
    Guid id,
    Models.PutTransactionRequestBodyJson body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |
| `body` | [`PutTransactionRequestBodyJson`](../../doc/models/put-transaction-request-body-json.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("b7dc6b43-45f8-4075-a4f0-5f53a7673526");
PutTransactionRequestBodyJson body = new PutTransactionRequestBodyJson
{
    Meta = ApiHelper.JsonDeserialize<object>("{}"),
};

try
{
    await transactionApi.PutTransactionAsync(
        id,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Refund

```csharp
PostRefundAsync(
    Guid id,
    Models.PostRefundRequestBodyJson body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |
| `body` | [`PostRefundRequestBodyJson`](../../doc/models/post-refund-request-body-json.md) | Body, Optional | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type object.

## Example Usage

```csharp
Guid id = new Guid("d5be49c9-1035-4718-8ea9-ae8642f12638");
PostRefundRequestBodyJson body = new PostRefundRequestBodyJson
{
    Total = 50,
};

try
{
    ApiResponse<object> result = await transactionApi.PostRefundAsync(
        id,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Void

```csharp
PostVoidAsync(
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
Guid id = new Guid("fb65aad6-0d2e-4f5e-b269-3eddc2fc7065");
try
{
    ApiResponse<object> result = await transactionApi.PostVoidAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Void or Refund

```csharp
PostVoidOrRefundAsync(
    Guid id,
    Models.PostVoidOrRefundRequestBodyJson body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |
| `body` | [`PostVoidOrRefundRequestBodyJson`](../../doc/models/post-void-or-refund-request-body-json.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("3e9afa46-6e98-4ceb-afee-b5d5ceb66c02");
PostVoidOrRefundRequestBodyJson body = new PostVoidOrRefundRequestBodyJson
{
    Total = 50,
};

try
{
    await transactionApi.PostVoidOrRefundAsync(
        id,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Capture

```csharp
PostCaptureAsync(
    Guid id,
    Models.PostCaptureRequestBodyJson body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |
| `body` | [`PostCaptureRequestBodyJson`](../../doc/models/post-capture-request-body-json.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("106a3f6a-91e5-4f04-bb62-62b545983b93");
PostCaptureRequestBodyJson body = new PostCaptureRequestBodyJson
{
    Total = 50,
};

try
{
    await transactionApi.PostCaptureAsync(
        id,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Related Transaction

```csharp
GetRelatedTransactionAsync(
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
Guid id = new Guid("c00ffecd-a725-445a-aa69-22ae42567f00");
try
{
    await transactionApi.GetRelatedTransactionAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Receipt

```csharp
PutReceiptAsync(
    Guid id,
    Models.PutReceiptMethod method,
    Models.PutReceiptRequestBodyJson body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |
| `method` | [`PutReceiptMethod`](../../doc/models/put-receipt-method.md) | Template, Required | - |
| `body` | [`PutReceiptRequestBodyJson`](../../doc/models/put-receipt-request-body-json.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("a5dfe5e0-325f-4ada-8f3f-0e43d8008bb5");
PutReceiptMethod method = PutReceiptMethod.Email;
PutReceiptRequestBodyJson body = new PutReceiptRequestBodyJson
{
    Email = "user@example.com",
    Phone = "string",
};

try
{
    await transactionApi.PutReceiptAsync(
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


# Post Receipt

```csharp
PostReceiptAsync(
    Guid id,
    Models.PostReceiptMethod method,
    object body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |
| `method` | [`PostReceiptMethod`](../../doc/models/post-receipt-method.md) | Template, Required | - |
| `body` | `object` | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("23a84d63-5733-4e9e-b078-1a3e15c155f0");
PostReceiptMethod method = PostReceiptMethod.Email;
try
{
    await transactionApi.PostReceiptAsync(
        id,
        method
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Email Receipt

```csharp
PutEmailReceiptAsync(
    Guid id,
    Models.PutEmailReceiptRequestBodyJson body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |
| `body` | [`PutEmailReceiptRequestBodyJson`](../../doc/models/put-email-receipt-request-body-json.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("0c573f40-814a-49c1-973a-0998b4d49fdd");
PutEmailReceiptRequestBodyJson body = new PutEmailReceiptRequestBodyJson
{
    Email = "user@example.com",
};

try
{
    await transactionApi.PutEmailReceiptAsync(
        id,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Email Receipt

```csharp
PostEmailReceiptAsync(
    Guid id,
    Models.PostEmailReceiptRequestBodyJson body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |
| `body` | [`PostEmailReceiptRequestBodyJson`](../../doc/models/post-email-receipt-request-body-json.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("ea1ecfc6-2cc5-41c2-a7e4-885d894aa241");
PostEmailReceiptRequestBodyJson body = new PostEmailReceiptRequestBodyJson
{
    Email = "user@example.com",
};

try
{
    await transactionApi.PostEmailReceiptAsync(
        id,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Sms Receipt

```csharp
PutSmsReceiptAsync(
    Guid id,
    Models.PutSmsReceiptRequestBodyJson body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |
| `body` | [`PutSmsReceiptRequestBodyJson`](../../doc/models/put-sms-receipt-request-body-json.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("b0e7e7cd-c3bc-468e-a52d-553205fe6266");
PutSmsReceiptRequestBodyJson body = new PutSmsReceiptRequestBodyJson
{
    Phone = "string",
};

try
{
    await transactionApi.PutSmsReceiptAsync(
        id,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Sms Receipt

```csharp
PostSmsReceiptAsync(
    Guid id,
    Models.PostSmsReceiptRequestBodyJson body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `Guid` | Template, Required | - |
| `body` | [`PostSmsReceiptRequestBodyJson`](../../doc/models/post-sms-receipt-request-body-json.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
Guid id = new Guid("11694b8e-b5d5-473c-b91d-914f5806bf49");
PostSmsReceiptRequestBodyJson body = new PostSmsReceiptRequestBodyJson
{
    Phone = "string",
};

try
{
    await transactionApi.PostSmsReceiptAsync(
        id,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Receipt Bulk Method

```csharp
PutReceiptBulkMethodAsync(
    Models.PutReceiptBulkMethodMethod method,
    Models.PutReceiptBulkMethodRequestBodyJson body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `method` | [`PutReceiptBulkMethodMethod`](../../doc/models/put-receipt-bulk-method-method.md) | Template, Required | - |
| `body` | [`PutReceiptBulkMethodRequestBodyJson`](../../doc/models/put-receipt-bulk-method-request-body-json.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
PutReceiptBulkMethodMethod method = PutReceiptBulkMethodMethod.Email;
PutReceiptBulkMethodRequestBodyJson body = new PutReceiptBulkMethodRequestBodyJson
{
    TransactionIds = new List<Guid>
    {
        new Guid("c29dcf19-ff14-4e95-840e-aa9ff5c44854"),
    },
};

try
{
    await transactionApi.PutReceiptBulkMethodAsync(
        method,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Put Receipt Bulk

```csharp
PutReceiptBulkAsync(
    Models.PutReceiptBulkRequestBodyJson body = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PutReceiptBulkRequestBodyJson`](../../doc/models/put-receipt-bulk-request-body-json.md) | Body, Optional | - |

## Response Type

`Task`

## Example Usage

```csharp
PutReceiptBulkRequestBodyJson body = new PutReceiptBulkRequestBodyJson
{
    TransactionIds = new List<Guid>
    {
        new Guid("f1dc205a-b708-421b-8fb7-db227a386486"),
    },
};

try
{
    await transactionApi.PutReceiptBulkAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Post Transaction Log

```csharp
PostTransactionLogAsync(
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
    await transactionApi.PostTransactionLogAsync();
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Transaction Funding

```csharp
GetTransactionFundingAsync(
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
Guid id = new Guid("97a483e2-c46f-44a6-8049-000ef8da33ee");
try
{
    await transactionApi.GetTransactionFundingAsync(id);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

