
# Put Restore Customer Bulk Request Body Json

*This model accepts additional fields of type Object.*

## Structure

`PutRestoreCustomerBulkRequestBodyJson`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Ids` | `List<UUID>` | Optional | - | List<UUID> getIds() | setIds(List<UUID> ids) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "ids": [
    "162e114c-e700-4bf6-a82b-e896e9189445"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

