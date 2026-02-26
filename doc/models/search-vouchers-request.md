
# Search Vouchers Request

Search vouchers request.

*This model accepts additional fields of type unknown.*

## Structure

`SearchVouchersRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `string \| undefined` | Optional | Identifier for an order.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `owners` | [`PersonName[]`](../../doc/models/person-name.md) | Required | List of owners with issued vouchers |
| `issuer` | `string` | Required, Constant | Issuer of the voucher<br><br>**Value**: `'SWAV_PAYMENT_GATEWAY'` |
| `voucherType` | [`VoucherType`](../../doc/models/voucher-type.md) | Required | Type of voucher |
| `merchantOrderReference` | `string` | Required | Reference for identifying an order.<br><br>**Constraints**: *Minimum Length*: `6`, *Maximum Length*: `7` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "orderId": "ord_s5raFzPCU3yqlVJiTcI7FN",
  "owners": [
    {
      "givenName": "John",
      "familyName": "Doe",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "issuer": "SWAV_PAYMENT_GATEWAY",
  "voucherType": "VTC",
  "merchantOrderReference": "PNR123",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

