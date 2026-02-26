# Wallet

Manage Digital wallet tokens

```ts
const walletApi = new WalletApi(client);
```

## Class Name

`WalletApi`


# Wallet-Store-Original-Token

Store original wallet token

```ts
async walletStoreOriginalToken(
  orderId: string,
  body?: SaveWalletPaymentTokenRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<WalletTokenizedToken>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `string` | Template, Required | The order to store the wallet token against.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `body` | [`SaveWalletPaymentTokenRequest \| undefined`](../../doc/models/save-wallet-payment-token-request.md) | Body, Optional | Request body containing the wallet token details. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### cpdIssuedJWT

`buyer`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`WalletTokenizedToken`](../../doc/models/wallet-tokenized-token.md).

## Example Usage

```ts
const orderId = 'ord_s5raFzPCU3yqlVJiTcI7FN';

const body: SaveWalletPaymentTokenRequest = {
  walletType: WalletType.ApplePay,
  token: { 'version': 'EC_v1', 'data': 'base64_encoded_payment_data', 'signature': 'base64_encoded_signature', 'header': { 'ephemeralPublicKey': 'base64_encoded_public_key', 'publicKeyHash': 'base64_encoded_hash', 'transactionId': 'a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6' } },
};

try {
  const response = await walletApi.walletStoreOriginalToken(
    orderId,
    body
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
    if (error instanceof ProblemError) {
      console.log(error.result);
    }
  }
}
```

## Example Response *(as JSON)*

```json
{
  "token": "ctk_abc123kljasds98ds1KJD7",
  "expiresAt": "2027-08-24T14:15:22Z",
  "displayName": "Visa 4242"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemError`](../../doc/models/problem-error.md) |

