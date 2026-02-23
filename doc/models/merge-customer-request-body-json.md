
# Merge Customer Request Body Json

*This model accepts additional fields of type Object.*

## Structure

`MergeCustomerRequestBodyJson`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Duplicates` | `List<UUID>` | Optional | - | List<UUID> getDuplicates() | setDuplicates(List<UUID> duplicates) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "duplicates": [
    "7d29292f-b705-4d68-91ef-f85dc49a187b"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

