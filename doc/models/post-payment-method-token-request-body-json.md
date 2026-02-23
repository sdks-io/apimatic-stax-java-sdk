
# Post Payment Method Token Request Body Json

*This model accepts additional fields of type Object.*

## Structure

`PostPaymentMethodTokenRequestBodyJson`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Token` | `String` | Optional | - | String getToken() | setToken(String token) |
| `CustomerId` | `UUID` | Optional | - | UUID getCustomerId() | setCustomerId(UUID customerId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "token": "string",
  "customer_id": "4d607326-71f7-4c23-b1ef-9856a6d63d5e",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

