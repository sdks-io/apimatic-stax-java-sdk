
# Post Verification Request Body Json

*This model accepts additional fields of type Object.*

## Structure

`PostVerificationRequestBodyJson`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PaymentMethodId` | `UUID` | Optional | - | UUID getPaymentMethodId() | setPaymentMethodId(UUID paymentMethodId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "payment_method_id": "3a64f5ce-e2f7-4809-991e-45ac6e95e0ab",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

