
# Put Publish Bulk Request Body Json

*This model accepts additional fields of type object.*

## Structure

`PutPublishBulkRequestBodyJson`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Ids` | `List<Guid>` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "ids": [
    "57c6352a-aabf-4ead-9f60-cf7df39abdc9"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

