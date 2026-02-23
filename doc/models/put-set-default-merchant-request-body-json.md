
# Put Set Default Merchant Request Body Json

*This model accepts additional fields of type Object.*

## Structure

`PutSetDefaultMerchantRequestBodyJson`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `MerchantId` | `UUID` | Optional | - | UUID getMerchantId() | setMerchantId(UUID merchantId) |
| `AdditionalProperties` | `Map<String, Object>` | Optional | - | Object getAdditionalProperty(String key) | additionalProperty(String key, Object value) |

## Example (as JSON)

```json
{
  "merchant_id": "195b4ff0-2c81-45b0-b052-698ee00a5291",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

