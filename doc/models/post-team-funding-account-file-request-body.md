
# Post Team Funding Account File Request Body

*This model accepts additional fields of type Object.*

## Structure

`PostTeamFundingAccountFileRequestBody`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `File` | `InputStream` | Optional | - | InputStream getFile() | setFile(InputStream file) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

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

