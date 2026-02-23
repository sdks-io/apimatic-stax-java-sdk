
# Put Receipt Bulk Method Request Body Json

*This model accepts additional fields of type Object.*

## Structure

`PutReceiptBulkMethodRequestBodyJson`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `TransactionIds` | `List<UUID>` | Optional | - | List<UUID> getTransactionIds() | setTransactionIds(List<UUID> transactionIds) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "transaction_ids": [
    "c29dcf19-ff14-4e95-840e-aa9ff5c44854"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

