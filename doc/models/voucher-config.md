
# Voucher Config

Configuration for Voucher.

*This model accepts additional fields of type unknown.*

## Structure

`VoucherConfig`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `issuer` | `string` | Required, Constant | Issuer of the voucher<br><br>**Value**: `'SWAV_PAYMENT_GATEWAY'` |
| `maxVouchers` | `number` | Required | The maximum number of vouchers that can be used for this order. |
| `maxAmount` | `number \| undefined` | Optional | The maximum amount that can be authorized with voucher in this order.<br>In most cases, this is the total amount of "PACKAGE" authorization group on the order. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "issuer": "SWAV_PAYMENT_GATEWAY",
  "maxVouchers": 8,
  "maxAmount": 30000,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

