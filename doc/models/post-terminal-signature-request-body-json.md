
# Post Terminal Signature Request Body Json

*This model accepts additional fields of type object.*

## Structure

`PostTerminalSignatureRequestBodyJson`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Signature` | `string` | Optional | - |
| `TransactionId` | `Guid?` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "signature": "string",
  "transaction_id": "2b27b12d-62c9-4de8-837c-b2d3152f887b",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

