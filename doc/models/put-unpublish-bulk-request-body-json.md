
# Put Unpublish Bulk Request Body Json

*This model accepts additional fields of type Object.*

## Structure

`PutUnpublishBulkRequestBodyJson`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Ids` | `List<UUID>` | Optional | - | List<UUID> getIds() | setIds(List<UUID> ids) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "ids": [
    "c6a05049-44fc-46ee-86ca-bb354bca4f45"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

