
# Post Invoice Payment Request Body Json

*This model accepts additional fields of type Object.*

## Structure

`PostInvoicePaymentRequestBodyJson`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `PaymentMethodId` | `UUID` | Optional | - | UUID getPaymentMethodId() | setPaymentMethodId(UUID paymentMethodId) |
| `ApplyBalance` | `Boolean` | Optional | - | Boolean getApplyBalance() | setApplyBalance(Boolean applyBalance) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "payment_method_id": "00aa237f-4511-4727-b657-6f13f8497a82",
  "apply_balance": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

