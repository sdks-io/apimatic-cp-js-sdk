
# Refund Transaction

A Refund Transaction is a transaction that is used to refund funds to a customer.

*This model accepts additional fields of type unknown.*

## Structure

`RefundTransaction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Required | Unique identifier for this transaction.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |
| `orderId` | `string \| undefined` | Optional | Identifier for an order.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `type` | [`Type2`](../../doc/models/type-2.md) | Required | Discriminator used to identify the type of transaction. |
| `failure` | [`TransactionFailure \| undefined`](../../doc/models/transaction-failure.md) | Optional | Details about a failure that happened on a transaction. |
| `createdAt` | `string \| undefined` | Optional | When the transaction was created. |
| `paymentProcessor` | [`PaymentProcessor \| undefined`](../../doc/models/payment-processor.md) | Optional | Acquirer or Payment Service Provider (PSP) that processed the payment. |
| `reason` | [`RefundReason \| undefined`](../../doc/models/refund-reason.md) | Optional | Optional merchant-defined reason for the refund. |
| `status` | [`RefundStatus`](../../doc/models/refund-status.md) | Required | Status of the refund. |
| `processedAt` | `string \| undefined` | Optional | When the refund was last processed.<br>A refund can be processed multiple times if it fails initially.<br>Note: this is different from `refundedAt` which is when the refund was successfully completed,<br>whereas `processedAt` is when refund processing started. |
| `refundedAt` | `string \| undefined` | Optional | When the refund was successfully completed. |
| `refundType` | [`RefundType`](../../doc/models/refund-type.md) | Required | Type of refund to do, either partial or full. The actual refund however can be for any amount regardless of this type.<br>The reason being that there may be fees so the refund can be full even though some amount is kept. |
| `refundMethod` | [`RefundMethod`](../../doc/models/refund-method.md) | Required | Method of refunding the payment. |
| `amount` | [`RefundTransactionAmount`](../../doc/models/refund-transaction-amount.md) | Required | Amount that was attempted. |
| `originalPaymentTransactions` | [`RelatedPayment[]`](../../doc/models/related-payment.md) | Required | Payment transaction(s) that are being refunded.<br><br>This will often only be a single transaction,<br>but there are situations depending on merchant configuration<br>where a single refund will be against multiple payments.<br><br>**Constraints**: *Minimum Items*: `1`, *Unique Items Required* |
| `refundingPaymentInstrument` | [`PaymentInstrument`](../../doc/models/containers/payment-instrument.md) | Required | The payment instrument that is being used in the transaction. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "id": "pay_s5raFzPCU3yqlVJiTcI7FN",
  "orderId": "ord_s5raFzPCU3yqlVJiTcI7FN",
  "type": "PAYMENT",
  "createdAt": "08/24/2019 14:15:22",
  "status": "REFUNDED",
  "processedAt": "08/24/2019 14:15:22",
  "refundedAt": "08/24/2019 14:15:22",
  "refundType": "FULL",
  "refundMethod": "ORIGINAL_PAYMENT_METHOD",
  "amount": {
    "value": 1000,
    "currency": "USD",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "originalPaymentTransactions": [
    {
      "id": "pay_abc123kjhg76asdfgewjhg",
      "amount": {
        "currency": "USD",
        "value": 10000,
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
  ],
  "refundingPaymentInstrument": {
    "method": "CARD",
    "card": {
      "token": "ctk_abc123def4567637823727",
      "scheme": "VISA",
      "cardholderFullName": "John Doe",
      "maskedNumber": "************1111",
      "displayName": "Visa 1111",
      "fundingType": "CREDIT",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "billingAddress": {
      "streetAddress1": "123 Main Street",
      "locality": "San Francisco",
      "region": "CA",
      "postalCode": "94107",
      "country": "US",
      "streetAddress2": "streetAddress26",
      "officeBoxNumber": "officeBoxNumber6",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "phone": {
      "phoneCountryCode": "+1",
      "phoneNumber": "5555555555",
      "isPhoneVerified": false,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "failure": {
    "module": "PAYMENT_PROCESSOR",
    "category": "TRANSACTION_ERROR",
    "reason": "reason8",
    "description": "description4",
    "attemptedAmount": {
      "currency": "currency2",
      "value": 82,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "paymentProcessor": {
    "name": "name8",
    "mid": "mid8",
    "externalTransactionId": "externalTransactionId8",
    "authorizationCode": "authorizationCode4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "reason": {
    "code": "code2",
    "description": "description4",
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

