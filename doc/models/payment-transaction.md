
# Payment Transaction

A Payment Transaction is a transaction that is processed by a payment processor.

*This model accepts additional fields of type unknown.*

## Structure

`PaymentTransaction`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Required | Unique identifier for this transaction.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |
| `orderId` | `string \| undefined` | Optional | Identifier for an order.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `type` | [`Type2`](../../doc/models/type-2.md) | Required | Discriminator used to identify the type of transaction. |
| `failure` | [`TransactionFailure \| undefined`](../../doc/models/transaction-failure.md) | Optional | Details about a failure that happened on a transaction. |
| `createdAt` | `string \| undefined` | Optional | When the transaction was created. |
| `paymentProcessor` | [`PaymentProcessor \| undefined`](../../doc/models/payment-processor.md) | Optional | Acquirer or Payment Service Provider (PSP) that processed the payment. |
| `status` | [`PaymentStatus`](../../doc/models/payment-status.md) | Required | States that a transaction can be in.<br><br><table><br>  <thead><br>    <tr><br>      <th>Status</th><br>      <th>Description</th><br>    </tr><br>  </thead><br>  <tbody><br>    <tr><br>      <td>AUTHORIZED</td><br>      <td>A transaction has been fully authorized and the funds are being held.</td><br>    </tr><br>    <tr><br>      <td>AUTHORIZE_FAILED</td><br>      <td>Authorization has failed. No funds are being held.</td><br>    </tr><br>    <tr><br>      <td>AUTHORIZE_INITIATED</td><br>      <td>A payment authorization has been initiated with CellPoint Digital.</td><br>    </tr><br>    <tr><br>      <td>CANCELED</td><br>      <td>Authorization has been canceled and no funds are being held anymore.</td><br>    </tr><br>    <tr><br>      <td>CANCELLATION_FAILED</td><br>      <td>Cancellation has failed. Funds are still held as part of the authorization.</td><br>    </tr><br>    <tr><br>      <td>CANCELLATION_INITIATED</td><br>      <td>Cancellation of funds have been initiated and is pending completion.</td><br>    </tr><br>    <tr><br>      <td>CAPTURED</td><br>      <td><br>        Authorized transaction that has been fully captured.<br>        Depending on how settlement is done by payment processor, funds have been moved from buyer's account to merchant's account.<br>      </td><br>    </tr><br>    <tr><br>      <td>CAPTURE_FAILED</td><br>      <td>Capture has failed. Funds are still held as part of the authorization, but have not moved.</td><br>    </tr><br>    <tr><br>      <td>CAPTURE_INITIATED</td><br>      <td>Capture has been initiated, but is pending completion.</td><br>    </tr><br>    <tr><br>      <td>CAPTURE_PENDING</td><br>      <td>Authorization has already happened, and the transaction has now been marked as pending for capture. Capture will take place automatically as per configured schedule.</td><br>    </tr><br>    <tr><br>      <td>CAPTURE_BATCHED</td><br>      <td>Authorization has already happened, and the transaction has been sent for capturing in a batch. Capture will finally take place automatically as per configured schedule.</td><br>    </tr><br>    <tr><br>      <td>PARTIALLY_CANCELED</td><br>      <td>Authorized transaction is partially canceled<td><br>    </tr><br>    <tr><br>      <td>PARTIALLY_CAPTURED</td><br>      <td>Authorized transaction is partially captured<td><br>    </tr><br>    <tr><br>      <td>PENDING_ACTION_COMPLETION</td><br>      <td>The transaction is in a state where an action has been initiated, but is pending completion.</td><br>    </tr><br>    <tr><br>      <td>CLOSED</td><br>      <td>The transaction that has previously failed has been closed to avoid its stagnation in review pools.</td><br>    </tr><br>  </tbody><br></table><br> |
| `authorizedAt` | `string \| undefined` | Optional | When the transaction was authorized. |
| `capturedAt` | `string \| undefined` | Optional | When the transaction's funds were captured.<br>If multiple captures have happened, this is the latest capture. |
| `canceledAt` | `string \| undefined` | Optional | When the transaction's authorization was canceled. |
| `refunds` | [`RelatedRefund[] \| undefined`](../../doc/models/related-refund.md) | Optional | List of refund transaction(s) that have happened for this payment.<br><br>**Constraints**: *Unique Items Required* |
| `hasFailedOver` | `boolean \| undefined` | Optional | If the transaction had to failover to a different payment processor.<br>List of failover failures can be found in `failovers` property. |
| `failovers` | [`Failover[] \| undefined`](../../doc/models/failover.md) | Optional | - |
| `pendingAuthorizeAmount` | [`PaymentTransactionPendingAuthorizeAmount \| undefined`](../../doc/models/payment-transaction-pending-authorize-amount.md) | Optional | If `status` is `AUTHORIZE_INITIATED` this is the amount that will be attempted to be authorized. |
| `authorizedAmount` | [`PaymentTransactionAuthorizedAmount \| undefined`](../../doc/models/payment-transaction-authorized-amount.md) | Optional | Amount that was authorized on the transaction. |
| `pendingCaptureAmount` | [`PaymentTransactionPendingCaptureAmount \| undefined`](../../doc/models/payment-transaction-pending-capture-amount.md) | Optional | If `status` is `CAPTURE_PENDING`, this will be the amount that will be captured. |
| `capturedAmount` | [`PaymentTransactionCapturedAmount \| undefined`](../../doc/models/payment-transaction-captured-amount.md) | Optional | Amount captured from an authorised transaction. |
| `refundedAmount` | [`PaymentTransactionRefundedAmount \| undefined`](../../doc/models/payment-transaction-refunded-amount.md) | Optional | Amount refunded from a captured transaction. |
| `pendingCancelAmount` | [`PaymentTransactionPendingCancelAmount \| undefined`](../../doc/models/payment-transaction-pending-cancel-amount.md) | Optional | During the cancellation process this will be the amount that will be canceled. |
| `canceledAmount` | [`PaymentTransactionCanceledAmount \| undefined`](../../doc/models/payment-transaction-canceled-amount.md) | Optional | Amount canceled from an authorized transaction. |
| `processingFee` | [`PaymentTransactionProcessingFee \| undefined`](../../doc/models/payment-transaction-processing-fee.md) | Optional | If there is a fee for using the payment method (i.e. $5 fee for using ACH), that should be included here. |
| `paymentInstrument` | [`PaymentInstrument`](../../doc/models/containers/payment-instrument.md) | Required | The payment instrument that is being used in the transaction. |
| `authorizationGroupId` | `string \| undefined` | Optional | Authorization group ID that this transaction belongs to. |
| `addressVerificationStatus` | [`AddressVerificationStatus \| undefined`](../../doc/models/address-verification-status.md) | Optional | Address Verification Status (AVS)<br><br><table><br><thead><br>  <tr><br>    <th>AVS Status</th><br>    <th>Description</th><br>  </tr><br></thead><br><tbody><br>  <tr><br>    <td>MATCH</td><br>    <td>Both address or postal code match</td><br>  </tr><br>  <tr><br>    <td>PARTIAL_MATCH_POSTAL_CODE_ONLY</td><br>    <td>postal code matches but address does not</td><br>  </tr><br>  <tr><br>    <td>PARTIAL_MATCH_ADDRESS_ONLY</td><br>    <td>address matches but postal code does not</td><br>  </tr><br>  <tr><br>    <td>FAILURE</td><br>    <td>neither address or postal code match</td><br>  </tr><br>  <tr><br>    <td>UNAVAILABLE</td><br>    <td>AVS is unavailable for card/country</td><br>  </tr><br></tbody><br></table><br> |
| `securityCodeStatus` | [`SecurityCodeMatchStatus \| undefined`](../../doc/models/security-code-match-status.md) | Optional | Security Code Status<br><br><table><br><thead><br>  <tr><br>    <th>Security Code Status</th><br>    <th>Description</th><br>  </tr><br></thead><br><tbody><br>  <tr><br>    <td>MATCH</td><br>    <td>Provided Security Code matches expected value.</td><br>  </tr><br>  <tr><br>    <td>NOT_PROVIDED</td><br>    <td>Security Code not provided.</td><br>  </tr><br>  <tr><br>    <td>FAILURE</td><br>    <td>Security Code does not match expected value.</td><br>  </tr><br>  <tr><br>    <td>UNAVAILABLE</td><br>    <td>Security Code check not available.</td><br>  </tr><br></tbody><br></table><br> |
| `fraudAssessments` | [`FraudAssessment[] \| undefined`](../../doc/models/fraud-assessment.md) | Optional | List of assessments on if the transaction is considered acceptable or not. |
| `action` | [`Action \| undefined`](../../doc/models/containers/action.md) | Optional | The action to be taken on the transaction. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "id": "pay_s5raFzPCU3yqlVJiTcI7FN",
  "orderId": "ord_s5raFzPCU3yqlVJiTcI7FN",
  "type": "PAYMENT",
  "createdAt": "08/24/2019 14:15:22",
  "status": "AUTHORIZED",
  "authorizedAt": "08/24/2019 14:15:22",
  "capturedAt": "08/24/2019 14:15:22",
  "canceledAt": "08/24/2019 14:15:22",
  "hasFailedOver": true,
  "paymentInstrument": {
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
  "authorizationGroupId": "INSURANCE",
  "addressVerificationStatus": "MATCH",
  "securityCodeStatus": "MATCH",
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
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

