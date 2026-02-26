
# Payment Methods for Order Get 200 Response

Available payment methods for the order.

*This model accepts additional fields of type unknown.*

## Structure

`PaymentMethodsForOrderGet200Response`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `availablePaymentMethods` | [`PaymentMethod[]`](../../doc/models/payment-method.md) | Required | **Constraints**: *Unique Items Required* |
| `cardMethodConfiguration` | [`CardConfig \| undefined`](../../doc/models/card-config.md) | Optional | Credit/Debit Card Payment Method that involves a card number (PAN), expiry, and security code. |
| `applePayMethodConfiguration` | [`ApplePayConfig \| undefined`](../../doc/models/apple-pay-config.md) | Optional | Configuration for Apple Pay. |
| `paypalMethodConfiguration` | [`PaypalConfig \| undefined`](../../doc/models/paypal-config.md) | Optional | Configuration for PayPal. |
| `upliftMethodConfiguration` | [`UpliftConfig \| undefined`](../../doc/models/uplift-config.md) | Optional | Configuration for Uplift. |
| `voucherMethodConfiguration` | [`VoucherConfig \| undefined`](../../doc/models/voucher-config.md) | Optional | Configuration for Voucher. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "availablePaymentMethods": [
    "CARD"
  ],
  "cardMethodConfiguration": {
    "supportedSchemes": [
      null,
      {},
      {}
    ],
    "requiredFields": [
      "ADDRESS_POSTAL_CODE",
      "ADDRESS_COUNTRY"
    ],
    "maxSplits": 68,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "applePayMethodConfiguration": {
    "merchantId": "merchantId6",
    "supportedSchemes": [
      "MASTERCARD"
    ],
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "paypalMethodConfiguration": {
    "clientId": "clientId0",
    "merchantId": "merchantId2",
    "bnCode": "bnCode6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "upliftMethodConfiguration": {
    "upId": "upId2",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "voucherMethodConfiguration": {
    "issuer": "issuer6",
    "maxVouchers": 218,
    "maxAmount": 240,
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

