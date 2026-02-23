
# Put Publish Bulk Request Body Json

*This model accepts additional fields of type Object.*

## Structure

`PutPublishBulkRequestBodyJson`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Ids` | `List<UUID>` | Optional | - | List<UUID> getIds() | setIds(List<UUID> ids) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "ids": [
    "57c6352a-aabf-4ead-9f60-cf7df39abdc9"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

