
# Delete Customer Bulk Request Body Json

*This model accepts additional fields of type Object.*

## Structure

`DeleteCustomerBulkRequestBodyJson`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Ids` | `List<UUID>` | Optional | - | List<UUID> getIds() | setIds(List<UUID> ids) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "ids": [
    "f48f0a02-1cad-4651-8ae4-6c707231f0f3"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

