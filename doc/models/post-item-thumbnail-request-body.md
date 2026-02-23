
# Post Item Thumbnail Request Body

*This model accepts additional fields of type object.*

## Structure

`PostItemThumbnailRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `File` | `Stream` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "file": "data:text/plain;name=string;base64,",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

