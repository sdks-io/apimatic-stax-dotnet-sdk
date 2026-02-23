
# Merge Customer Request Body Json

*This model accepts additional fields of type object.*

## Structure

`MergeCustomerRequestBodyJson`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Duplicates` | `List<Guid>` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "duplicates": [
    "7d29292f-b705-4d68-91ef-f85dc49a187b"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

