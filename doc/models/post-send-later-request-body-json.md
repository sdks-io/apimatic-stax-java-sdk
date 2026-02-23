
# Post Send Later Request Body Json

*This model accepts additional fields of type Object.*

## Structure

`PostSendLaterRequestBodyJson`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `SendAt` | `LocalDateTime` | Optional | - | LocalDateTime getSendAt() | setSendAt(LocalDateTime sendAt) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "send_at": "2026-02-19T11:30:08.0367268Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

