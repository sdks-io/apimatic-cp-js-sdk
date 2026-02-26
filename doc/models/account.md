
# Account

Account information for the buyer.

*This model accepts additional fields of type unknown.*

## Structure

`Account`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `username` | `string` | Required | Username of the buyer. |
| `emailAddress` | `string` | Required | User email address |
| `accountType` | [`AccountType \| undefined`](../../doc/models/account-type.md) | Optional | - |
| `accountStatus` | [`AccountStatus \| undefined`](../../doc/models/account-status.md) | Optional | **Default**: `AccountStatus.Active` |
| `accountLevel` | `string \| undefined` | Optional | Merchant defined level of the account. |
| `dateOfBirth` | `string \| undefined` | Optional | The shopper's date of birth.<br><br>Format ISO-8601: YYYY-MM-DD |
| `gender` | [`Gender \| undefined`](../../doc/models/gender.md) | Optional | Genders for individuals |
| `history` | [`BuyerHistory \| undefined`](../../doc/models/buyer-history.md) | Optional | Buyer's account history, used for fraud checks. |
| `isMobileAppInstalled` | `boolean \| undefined` | Optional | If buyer has installed the merchant's mobile app. |
| `loyaltyAccount` | [`LoyaltyAccount \| undefined`](../../doc/models/loyalty-account.md) | Optional | Loyalty account information. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "username": "johnsmith001",
  "emailAddress": "john.smith@example.com",
  "accountType": "INDIVIDUAL",
  "accountStatus": "ACTIVE",
  "accountLevel": "GOLD",
  "dateOfBirth": "1970-01-01",
  "gender": "FEMALE",
  "isMobileAppInstalled": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

