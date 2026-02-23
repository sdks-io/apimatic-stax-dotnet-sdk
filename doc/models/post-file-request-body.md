
# Post File Request Body

*This model accepts additional fields of type object.*

## Structure

`PostFileRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `File` | `Stream` | Optional | - |
| `Tag` | `string` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "file": "data:text/plain;name=string;base64,",
  "tag": "string",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

