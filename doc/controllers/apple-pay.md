# Apple Pay

```ts
const applePayApi = new ApplePayApi(client);
```

## Class Name

`ApplePayApi`


# Apple-Pay-Store-Encrypted-Token

**This endpoint is deprecated.**

Stores an Apple Pay token for later use.

```ts
async applePayStoreEncryptedToken(
  orderId: string,
  idempotencyKey?: string,
  body?: SavePkPaymentTokenRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AppleTokenizedToken>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `string` | Template, Required | The order to store the Apple Pay token against.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `idempotencyKey` | `string \| undefined` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`SavePkPaymentTokenRequest \| undefined`](../../doc/models/save-pk-payment-token-request.md) | Body, Optional | RequestBody containing the encrypted Apple Pay token. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### cpdIssuedJWT

`buyer`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AppleTokenizedToken`](../../doc/models/apple-tokenized-token.md).

## Example Usage

```ts
const orderId = 'ord_s5raFzPCU3yqlVJiTcI7FN';

const idempotencyKey = '37ca9c97-d1d1-4c62-89e8-706891a563ed';

const body: SavePkPaymentTokenRequest = {
  merchantId: 'MERCH123',
  pkPaymentToken: {
    transactionIdentifier: 'a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6',
    paymentMethod: {
      network: 'Visa',
      type: 'debit',
    },
    paymentData: {
      data: 'ZGF0YQ==',
      signature: 'c2lnbmF0dXJl',
      header: {
        publicKeyHash: 'aGFzaA==',
        ephemeralPublicKey: 'cHVibGljX2tleQ==',
        transactionId: 'a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6',
      },
      version: 'EC_v1',
    },
  },
};

try {
  const response = await applePayApi.applePayStoreEncryptedToken(
    orderId,
    idempotencyKey,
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
  "displayName": "Visa 4242",
  "orderId": "ord_abc123kljasds98ds1KJD7",
  "scheme": "MASTERCARD"
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemError`](../../doc/models/problem-error.md) |

