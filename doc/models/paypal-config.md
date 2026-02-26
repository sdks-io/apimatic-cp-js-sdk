
# Paypal Config

Configuration for PayPal.

*This model accepts additional fields of type unknown.*

## Structure

`PaypalConfig`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `clientId` | `string` | Required | Merchant's PayPal client ID |
| `merchantId` | `string \| undefined` | Optional | Merchant's PayPal merchant ID |
| `bnCode` | `string \| undefined` | Optional | Merchant's PayPal business number code, used for tracking and reporting. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "clientId": "A1B2C3D4E5F6G7H8I9J0K1L2M3N4O5P6Q7R8S9T0U1V2W3X4Y5Z6",
  "merchantId": "FY4YC66TBU3EW",
  "bnCode": "FLAVORsb-i478hj29867728_XY",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

