
# OAuth 2 Client Credentials Grant



Documentation for accessing and setting credentials for cpdIssuedJWT.

## Auth Credentials

| Name | Type | Description | Setter |
|  --- | --- | --- | --- |
| oauthClientId | `string` | OAuth 2 Client ID | `oauthClientId` |
| oauthClientSecret | `string` | OAuth 2 Client Secret | `oauthClientSecret` |
| oauthToken | `OauthToken` | Object for storing information about the OAuth token | `oauthToken` |
| oauthScopes | `OauthScopeCpdIssuedJwt[]` | List of scopes that apply to the OAuth token | `oauthScopes` |
| oauthClockSkew | `number` | Clock skew time in seconds applied while checking the OAuth Token expiry. | `clockSkew` |
| oauthTokenProvider | `(lastOAuthToken: OauthToken \| undefined, authManager: CpdIssuedJwtManager) => Promise<OauthToken>` | Registers a callback for oAuth Token Provider used for automatic token fetching/refreshing. | `oauthTokenProvider` |
| oauthOnTokenUpdate | `(token: OauthToken) => void` | Registers a callback for token update event. | `oauthOnTokenUpdate` |



**Note:** Auth credentials can be set using `cpdIssuedJwtCredentials` object in the client.

## Usage Example

### Client Initialization

You must initialize the client with *OAuth 2.0 Client Credentials Grant* credentials as shown in the following code snippet. This will fetch the OAuth token automatically when any of the endpoints, requiring *OAuth 2.0 Client Credentials Grant* authentication, are called.

```ts
import { Client, OauthScopeCpdIssuedJwt } from 'apimatic-cp-sdk';

const client = new Client({
  cpdIssuedJwtCredentials: {
    oauthClientId: 'OAuthClientId',
    oauthClientSecret: 'OAuthClientSecret',
    oauthScopes: [
      OauthScopeCpdIssuedJwt.Buyer,
      OauthScopeCpdIssuedJwt.Dashboardsview
    ]
  },
});
```



Your application can also manually provide an OAuthToken using the setter `oauthToken` in `cpdIssuedJwtCredentials` object. This function takes in an instance of OAuthToken containing information for authorizing client requests and refreshing the token itself.

You must have initialized the client with scopes for which you need permission to access.

### Scopes

Scopes enable your application to only request access to the resources it needs while enabling users to control the amount of access they grant to your application. Available scopes are defined in the [`OauthScopeCpdIssuedJwt`](../../doc/models/oauth-scope-cpd-issued-jwt.md) enumeration.

| Scope Name | Description |
|  --- | --- |
| `Buyer` | Pay for a created order |
| `Dashboardsview` | View dashboards in MSS |
| `DocumentProxy` | Transmit card data to third parties |
| `Noteswrite` | Able to create notes on orders and transactions |
| `Notesread` | Able to read notes on orders and transactions |
| `Ordersdownload` | Download order data |
| `Ordersread` | Read order details |
| `Orderswrite` | Create,modify, or cancel an order |
| `OrdersretryFraud` | Able to retry a transaction in the fraud review queue |
| `Paymentsbulk` | Able to do bulk action on payment transaction |
| `Paymentscancel` | Able to do cancel action on a payment transaction |
| `Paymentscapture` | Able to do capture action on a payment transaction |
| `PaymentscaptureEdit` | Able to edit capture amount in MSS |
| `Paymentsdownload` | Able to download payment transaction data |
| `Paymentswrite` | Create a payment transaction for automatic processing |
| `Paymentsclose` | Able to close a payment transaction |
| `PaymentscaptureReconcile` | Able to view and perform reconcile action on capture transactions in the reconciliation queue |
| `QueuesexternalCancelFailure` | Able to view external cancel failure transactions |
| `QueuesexternalCaptureFailure` | Able to view external capture failure transactions |
| `QueuesexternalRefundFailure` | Able to view external refund failure transactions |
| `QueueshighValueAuthorized` | Able to view high value authorization transaction |
| `QueuesinternalCancelFailure` | Able to view internal cancel failure transactions |
| `QueuesinternalCaptureFailure` | Able to view internal capture failure transactions |
| `QueuesinternalRefundFailure` | Able to view internal refund failure transactions |
| `QueuesreconciliationFailure` | Able to view reconciliation message failure transaction |
| `Refundsbulk` | Able to perform bulk actions on refund transaction |
| `Refundsdownload` | Able to download refund data |
| `Refundsrefund` | Able to do manual refund action on a refund transaction |
| `Refundswrite` | Able to create and edit refunds |
| `Refundsclose` | Able to close a refund transaction |
| `RefundsrefundReconcile` | Able to view and perform reconcile action on refund transactions in the reconciliation queue |
| `ReviewPoolpostauthFraudRetry` | Able to view transactions in the post-auth fraud retry review pool |

### Adding OAuth Token Update Callback

Whenever the OAuth Token gets updated, the provided callback implementation will be executed. For instance, you may use it to store your access token whenever it gets updated.

```ts
import { Client, OauthScopeCpdIssuedJwt, OauthToken } from 'apimatic-cp-sdk';

const client = new Client({
  cpdIssuedJwtCredentials: {
    oauthClientId: 'OAuthClientId',
    oauthClientSecret: 'OAuthClientSecret',
    oauthScopes: [
      OauthScopeCpdIssuedJwt.Buyer,
      OauthScopeCpdIssuedJwt.Dashboardsview
    ],
    oauthOnTokenUpdate: (token: OauthToken) => {
      // Add the callback handler to perform operations like save to DB or file etc.
      // It will be triggered whenever the token gets updated
      saveTokenToDatabase(token);
    }
  },
});
```

### Adding Custom OAuth Token Provider

To authorize a client using a stored access token, set up the `oauthTokenProvider` in `cpdIssuedJwtCredentials` along with the other auth parameters before creating the client:

```ts
import {
  Client,
  CpdIssuedJwtManager,
  OauthScopeCpdIssuedJwt,
  OauthToken,
} from 'apimatic-cp-sdk';

const client = new Client({
  cpdIssuedJwtCredentials: {
    oauthClientId: 'OAuthClientId',
    oauthClientSecret: 'OAuthClientSecret',
    oauthScopes: [
      OauthScopeCpdIssuedJwt.Buyer,
      OauthScopeCpdIssuedJwt.Dashboardsview
    ],
    oauthTokenProvider: (lastOAuthToken: OauthToken | undefined, authManager: CpdIssuedJwtManager) => {
      // Add the callback handler to provide a new OAuth token
      // It will be triggered whenever the lastOAuthToken is undefined or expired
      return loadTokenFromDatabase() ?? authManager.fetchToken();
    }
  },
});
```


