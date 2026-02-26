
# Wallet Payment Instrument

A payment instrument that is stored in the user's wallet.

*This model accepts additional fields of type unknown.*

## Structure

`WalletPaymentInstrument`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `method` | [`PaymentMethod`](../../doc/models/payment-method.md) | Required | Payment method type. |
| `walletPayment` | [`WalletInstrumentWalletNode`](../../doc/models/wallet-instrument-wallet-node.md) | Required | Wallet token that was used in the payment. |
| `billingAddress` | [`PostalAddress`](../../doc/models/postal-address.md) | Required | A mailing address. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "method": "CARD",
  "walletPayment": {
    "walletType": "APPLE_PAY",
    "token": "ctk_abc123def4568dj3h27sa9",
    "scheme": "VISA",
    "displayName": "Visa 4242",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "billingAddress": {
    "streetAddress1": "1600 Amphitheatre Pkwy",
    "streetAddress2": "Apt 200",
    "officeBoxNumber": "P.O. Box 37",
    "locality": "Mountain View",
    "region": "CA",
    "postalCode": "94043",
    "country": "US",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

