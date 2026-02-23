
# Post Credit Request Body Json

*This model accepts additional fields of type object.*

## Structure

`PostCreditRequestBodyJson`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentMethodId` | `Guid?` | Optional | - |
| `Total` | `double?` | Optional | - |
| `Meta` | `object` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "payment_method_id": "c00a2852-cac9-48b2-ac7f-7a22243caae6",
  "total": 50.0,
  "meta": {},
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

