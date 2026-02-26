
# Uplift Payment Instrument

The Uplift payment instrument used in the transaction.

*This model accepts additional fields of type unknown.*

## Structure

`UpliftPaymentInstrument`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `method` | `string` | Required, Constant | Discriminator for Uplift payment instrument.<br><br>**Value**: `'UPLIFT'` |
| `upId` | `string` | Required | Merchant's Uplift client ID |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "method": "UPLIFT",
  "upId": "A1B2C3D4E5F6G7H8I9J0K1L2M3N4O5P6Q7R8S9T0U1V2W3X4Y5Z6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

