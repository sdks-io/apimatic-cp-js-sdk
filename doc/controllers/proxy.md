# Proxy

Transmit card data to third parties

```ts
const proxyApi = new ProxyApi(client);
```

## Class Name

`ProxyApi`


# Document-Proxy

A client can use this endpoint to transmit card data to a third party. The third party can then use the card data to process a payment on behalf of the client.

The client is never in possession of the card data. The third party is responsible for the security of the card data.

Third parties must be registered with Cellpoint and configured to receive card data from the client.

The client must have a valid access token to use this endpoint.

```ts
async documentProxy(
  targetHost: string,
  targetEndpoint: string,
  targetAuthentication: string,
  targetJsonPathCardNumber: string,
  targetJsonPathExpiryDate: string,
  targetJsonPathSecurityCode: string,
  body: unknown,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `targetHost` | `string` | Header, Required | Host where the request will be forwarded. Must have been previously registered with Cellpoint. |
| `targetEndpoint` | `string` | Header, Required | Endpoint where the request will be forwarded. |
| `targetAuthentication` | `string` | Header, Required | Contains a token which will be used to authenticate the request to the target server. |
| `targetJsonPathCardNumber` | `string` | Header, Required | Contains the JSON Path of the PAN field in the request. In the body, this field should contain the Cellpoint generated token which is associated with the card data. |
| `targetJsonPathExpiryDate` | `string` | Header, Required | Contains the JSON Path of the expiry date field in the request. |
| `targetJsonPathSecurityCode` | `string` | Header, Required | Contains the JSON Path of the security code field in the request. |
| `body` | `unknown` | Body, Required | The request body must be a JSON object. The object will be forwarded to the target server, with the paths specified in the headers replaced with the card data. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### cpdIssuedJWT

`document-proxy`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const targetHost = 'https://api.example.com';

const targetEndpoint = '/purchase/v5';

const targetAuthentication = 'eyJhbGciOiJ';

const targetJsonPathCardNumber = '$.purchaseRequest.paymentDetails.cardDetails.cardNumber';

const targetJsonPathExpiryDate = '$.purchaseRequest.paymentDetails.cardDetails.expiryDate';

const targetJsonPathSecurityCode = '$.purchaseRequest.paymentDetails.cardDetails.securityCode';

const body = { 'purchaseRequest': { 'paymentDetails': { 'cardDetails': { 'cardNumber': 'cpd_token_abc123def456', 'expiryDate': '1220' } } } };

try {
  const response = await proxyApi.documentProxy(
    targetHost,
    targetEndpoint,
    targetAuthentication,
    targetJsonPathCardNumber,
    targetJsonPathExpiryDate,
    targetJsonPathSecurityCode,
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemError`](../../doc/models/problem-error.md) |
| 401 | Authorization Required | `ApiError` |
| 404 | Resource Not Found | `ApiError` |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemError`](../../doc/models/problem-error.md) |
| 500 | Internal Server Error | [`ProblemError`](../../doc/models/problem-error.md) |
| 502 | Bad Gateway | `ApiError` |
| 503 | Service Unavailable | `ApiError` |

