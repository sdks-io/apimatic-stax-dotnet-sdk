
# Put Unpublish Bulk Request Body Json

*This model accepts additional fields of type object.*

## Structure

`PutUnpublishBulkRequestBodyJson`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Ids` | `List<Guid>` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "ids": [
    "c6a05049-44fc-46ee-86ca-bb354bca4f45"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

