
# Put Send Invoice Bulk Request Body Json

*This model accepts additional fields of type Object.*

## Structure

`PutSendInvoiceBulkRequestBodyJson`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `InvoiceIds` | `List<UUID>` | Optional | - | List<UUID> getInvoiceIds() | setInvoiceIds(List<UUID> invoiceIds) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "invoice_ids": [
    "b2306869-442a-421c-8b1e-87e1077724fe"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

