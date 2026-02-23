
# Put Send Invoice Bulk Request Body Json

*This model accepts additional fields of type object.*

## Structure

`PutSendInvoiceBulkRequestBodyJson`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `InvoiceIds` | `List<Guid>` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "invoice_ids": [
    "b2306869-442a-421c-8b1e-87e1077724fe"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

