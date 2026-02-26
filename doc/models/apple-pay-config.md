
# Apple Pay Config

Configuration for Apple Pay.

*This model accepts additional fields of type unknown.*

## Structure

`ApplePayConfig`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `merchantId` | `string` | Required | Merchant identifier to be used for the payment |
| `supportedSchemes` | [`CardScheme[]`](../../doc/models/card-scheme.md) | Required | Card Schemes(without configuration) supported for payment |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "merchantId": "merchant.app.companyname.api.payments.test",
  "supportedSchemes": [
    "UNION_PAY",
    "VISA"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

