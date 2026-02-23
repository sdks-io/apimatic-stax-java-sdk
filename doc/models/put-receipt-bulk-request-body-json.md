
# Put Receipt Bulk Request Body Json

*This model accepts additional fields of type Object.*

## Structure

`PutReceiptBulkRequestBodyJson`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `TransactionIds` | `List<UUID>` | Optional | - | List<UUID> getTransactionIds() | setTransactionIds(List<UUID> transactionIds) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "transaction_ids": [
    "f1dc205a-b708-421b-8fb7-db227a386486"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

