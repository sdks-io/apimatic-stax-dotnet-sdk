
# Put Receipt Bulk Method Request Body Json

*This model accepts additional fields of type object.*

## Structure

`PutReceiptBulkMethodRequestBodyJson`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransactionIds` | `List<Guid>` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "transaction_ids": [
    "c29dcf19-ff14-4e95-840e-aa9ff5c44854"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

