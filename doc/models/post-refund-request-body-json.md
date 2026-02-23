
# Post Refund Request Body Json

*This model accepts additional fields of type object.*

## Structure

`PostRefundRequestBodyJson`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Total` | `double?` | Optional | Partial refund amount (omit for full refund) |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "total": 50.0,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

