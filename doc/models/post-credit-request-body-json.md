
# Post Credit Request Body Json

*This model accepts additional fields of type Object.*

## Structure

`PostCreditRequestBodyJson`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PaymentMethodId` | `UUID` | Optional | - | UUID getPaymentMethodId() | setPaymentMethodId(UUID paymentMethodId) |
| `Total` | `Double` | Optional | - | Double getTotal() | setTotal(Double total) |
| `Meta` | `Object` | Optional | - | Object getMeta() | setMeta(Object meta) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "payment_method_id": "c00a2852-cac9-48b2-ac7f-7a22243caae6",
  "total": 50.0,
  "meta": {},
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

