
# Put Receipt Bulk Request Body Json

*This model accepts additional fields of type object.*

## Structure

`PutReceiptBulkRequestBodyJson`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TransactionIds` | `List<Guid>` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "transaction_ids": [
    "f1dc205a-b708-421b-8fb7-db227a386486"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

