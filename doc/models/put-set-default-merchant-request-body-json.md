
# Put Set Default Merchant Request Body Json

*This model accepts additional fields of type object.*

## Structure

`PutSetDefaultMerchantRequestBodyJson`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MerchantId` | `Guid?` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "merchant_id": "195b4ff0-2c81-45b0-b052-698ee00a5291",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

