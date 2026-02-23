
# Post Refund Request Body Json

*This model accepts additional fields of type Object.*

## Structure

`PostRefundRequestBodyJson`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Total` | `Double` | Optional | Partial refund amount (omit for full refund) | Double getTotal() | setTotal(Double total) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "total": 50.0,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

