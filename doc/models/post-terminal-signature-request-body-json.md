
# Post Terminal Signature Request Body Json

*This model accepts additional fields of type Object.*

## Structure

`PostTerminalSignatureRequestBodyJson`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `Signature` | `String` | Optional | - | String getSignature() | setSignature(String signature) |
| `TransactionId` | `UUID` | Optional | - | UUID getTransactionId() | setTransactionId(UUID transactionId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "signature": "string",
  "transaction_id": "2b27b12d-62c9-4de8-837c-b2d3152f887b",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

