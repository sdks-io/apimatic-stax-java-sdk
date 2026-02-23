
# Post File Request Body

*This model accepts additional fields of type Object.*

## Structure

`PostFileRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `File` | `InputStream` | Optional | - | InputStream getFile() | setFile(InputStream file) |
| `Tag` | `String` | Optional | - | String getTag() | setTag(String tag) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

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

