
# Post Invoice Payment Request Body Json

*This model accepts additional fields of type object.*

## Structure

`PostInvoicePaymentRequestBodyJson`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `PaymentMethodId` | `Guid?` | Optional | - |
| `ApplyBalance` | `bool?` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "payment_method_id": "00aa237f-4511-4727-b657-6f13f8497a82",
  "apply_balance": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

