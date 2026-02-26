# Cards

Manage cards

```ts
const cardsApi = new CardsApi(client);
```

## Class Name

`CardsApi`

## Methods

* [Card-Tokenize](../../doc/controllers/cards.md#card-tokenize)
* [External-Card-Tokenize](../../doc/controllers/cards.md#external-card-tokenize)
* [Card-Scheme-Lookup](../../doc/controllers/cards.md#card-scheme-lookup)


# Card-Tokenize

Tokenize a card to use for a later authorization.

Tokenization is useful to prevent other parts system from having to interact with PCI information.

Tokens are single-use and will expire after 15 minutes.

```ts
async cardTokenize(
  orderId: string,
  body?: Card,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TokenizedCard>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `string` | Template, Required | Order to retrieve the payment methods that the buyer has available to pay for it with.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `body` | [`Card \| undefined`](../../doc/models/card.md) | Body, Optional | Request body containing the card details. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### cpdIssuedJWT

`buyer`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TokenizedCard`](../../doc/models/tokenized-card.md).

## Example Usage

```ts
const orderId = 'ord_abc123kljasds98ds1KJD7';

const body: Card = {
  cardholderFullName: 'John Francis Smith',
  number: '4761120010000492',
  expiryMonth: '11',
  expiryYear: '22',
  securityCode: '123',
};

try {
  const response = await cardsApi.cardTokenize(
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
  "scheme": "VISA",
  "cardholderFullName": "Jane Doe",
  "maskedNumber": "************4242",
  "displayName": "Visa 4242",
  "billingAddress": {
    "streetAddress1": "123 Main St",
    "locality": "Anytown",
    "region": "CA",
    "postalCode": "12345",
    "country": "US"
  },
  "phone": {
    "phoneNumber": "5551234567",
    "phoneCountryCode": "+1"
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemError`](../../doc/models/problem-error.md) |


# External-Card-Tokenize

Tokenize an externally tokenized data to use for a later authorization.

Tokenization is useful to prevent other parts system from having to interact with PCI information.

Tokens are single-use and will expire after 15 minutes.

Unlike the regular tokenization, this endpoint is used to tokenize data that has already been tokenized by a third party,
such as a payment gateway or a wallet provider. Such data typically billing details too.

This endpoint will return these billing details.

```ts
async externalCardTokenize(
  orderId: string,
  body?: ExternallyTokenizedCard,
  requestOptions?: RequestOptions
): Promise<ApiResponse<TokenizedCardWithContactData>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `string` | Template, Required | Order to retrieve the payment methods that the buyer has available to pay for it with.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `body` | [`ExternallyTokenizedCard \| undefined`](../../doc/models/externally-tokenized-card.md) | Body, Optional | Request body containing the card details. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### cpdIssuedJWT

`buyer`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`TokenizedCardWithContactData`](../../doc/models/tokenized-card-with-contact-data.md).

## Example Usage

```ts
const orderId = 'ord_s5raFzPCU3yqlVJiTcI7FN';

const body: ExternallyTokenizedCard = {
  encryptedCardData: 'eyJlbmMiOiJBMTI4Q0JDLUhTMjU2IiwiYWxnIjoiUlNBLU9BRVAifQ.g1_vaw34y2h...',
  psp: 'FLEX_PAY',
};

try {
  const response = await cardsApi.externalCardTokenize(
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
  "scheme": "VISA",
  "cardholderFullName": "Jane Doe",
  "maskedNumber": "************4242",
  "displayName": "Visa 4242",
  "billingAddress": {
    "streetAddress1": "123 Main St",
    "locality": "Anytown",
    "region": "CA",
    "postalCode": "12345",
    "country": "US"
  },
  "phone": {
    "phoneNumber": "5551234567",
    "phoneCountryCode": "+1"
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemError`](../../doc/models/problem-error.md) |


# Card-Scheme-Lookup

Lookup the card scheme via BIN data.

```ts
async cardSchemeLookup(
  body?: Bin,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PaymentsV1SchemesResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`Bin \| undefined`](../../doc/models/bin.md) | Body, Optional | Request body containing the card BIN. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### cpdIssuedJWT

`buyer`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PaymentsV1SchemesResponse`](../../doc/models/payments-v1-schemes-response.md).

## Example Usage

```ts
const body: Bin = {
  bin: '123456',
};

try {
  const response = await cardsApi.cardSchemeLookup(body);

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
  "cardSchemes": [
    "VISA",
    "UATP"
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemError`](../../doc/models/problem-error.md) |

