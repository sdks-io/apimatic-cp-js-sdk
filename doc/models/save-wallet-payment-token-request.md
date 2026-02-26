
# Save Wallet Payment Token Request

Wrapper object for saving wallet token request

*This model accepts additional fields of type unknown.*

## Structure

`SaveWalletPaymentTokenRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `walletType` | [`WalletType`](../../doc/models/wallet-type.md) | Required | Digital wallet type |
| `token` | `unknown` | Required | Original wallet token with metadata, the one that is received from the wallet service. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "walletType": "APPLE_PAY",
  "token": {
    "walletToken": ""
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

