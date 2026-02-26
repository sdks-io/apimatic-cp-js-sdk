
# Voucher Payment Instrument

A payment instrument used for voucher-based transactions.

*This model accepts additional fields of type unknown.*

## Structure

`VoucherPaymentInstrument`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `method` | [`PaymentMethod`](../../doc/models/payment-method.md) | Required | Payment method type. |
| `id` | `string` | Required | **Constraints**: *Maximum Length*: `50` |
| `merchantOrderReference` | `string \| undefined` | Optional | Reference for identifying an order in the merchant's system. This is mandatory for some issuers, such as SWAV.<br><br>**Constraints**: *Maximum Length*: `50` |
| `issuer` | `string` | Required, Constant | Issuer of the voucher<br><br>**Value**: `'SWAV_PAYMENT_GATEWAY'` |
| `number` | `string \| undefined` | Optional | The type number of the voucher.<br><br>**Constraints**: *Maximum Length*: `50` |
| `type` | [`VoucherType \| undefined`](../../doc/models/voucher-type.md) | Optional | Type of voucher |
| `owner` | [`Owner \| undefined`](../../doc/models/owner.md) | Optional | - |
| `amount` | [`NonNegativeAmount \| undefined`](../../doc/models/non-negative-amount.md) | Optional | The amount available on the voucher, at the latest transaction event. In a refund scenario, this is the amount that will be refunded to this voucher. |
| `createdAt` | `string \| undefined` | Optional | Date-time that asset was created. |
| `expiresAt` | `string \| undefined` | Optional | Date-time that asset is set to expire. |
| `custom` | `Record<string, string> \| undefined` | Optional | Custom data to attach as a pass through for the voucher.<br><br>**No sensative data should ever be passed in custom fields.**<br><br>> Note: These properties are not used by CellPoint Digital for any payment processing and will not be passed to any acquirers. |
| `isValid` | `boolean \| undefined` | Optional | Indicates whether this voucher is currently valid and can be used for payment or refund operations.<br>This reflects the usability of the voucher at the time of the request considering issuer status,<br>activation, expiration and any other business rules. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "method": "VOUCHER",
  "id": "vch_abc123def456",
  "issuer": "SWAV_PAYMENT_GATEWAY",
  "number": "1100000000000001",
  "type": "VTC",
  "owner": {
    "givenName": "Jane",
    "familyName": "Doe",
    "id": "id4",
    "loyaltyAccountId": "loyaltyAccountId4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "amount": {
    "currency": "USD",
    "value": 10000,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "isValid": true,
  "merchantOrderReference": "merchantOrderReference6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

