
# Payment Processor

Acquirer or Payment Service Provider (PSP) that processed the payment.

*This model accepts additional fields of type unknown.*

## Structure

`PaymentProcessor`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `name` | `string` | Required | Name of the payment processor.<br><br>**Constraints**: *Maximum Length*: `100` |
| `mid` | `string \| undefined` | Optional | Merchant Id (MID) used with the payment processor. |
| `externalTransactionId` | `string \| undefined` | Optional | Transaction Identifer in the external payment processor's system. |
| `authorizationCode` | `string \| undefined` | Optional | Authorization code received from payment processor. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "name": "Chase",
  "mid": "MERCHANT-ID-123",
  "externalTransactionId": "CHASEsID-5115-4fb0-aaeb-bd7d92ecbbc2",
  "authorizationCode": "authorizationCode",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

