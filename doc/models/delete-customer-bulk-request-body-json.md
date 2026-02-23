
# Delete Customer Bulk Request Body Json

*This model accepts additional fields of type object.*

## Structure

`DeleteCustomerBulkRequestBodyJson`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Ids` | `List<Guid>` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "ids": [
    "f48f0a02-1cad-4651-8ae4-6c707231f0f3"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

