# Payment Methods

```ts
const paymentMethodsApi = new PaymentMethodsApi(client);
```

## Class Name

`PaymentMethodsApi`

## Methods

* [Orders-Get-Payment-Methods](../../doc/controllers/payment-methods.md#orders-get-payment-methods)
* [Orders-Search-Vouchers](../../doc/controllers/payment-methods.md#orders-search-vouchers)


# Orders-Get-Payment-Methods

Gets the payment methods available for a given order id.

```ts
async ordersGetPaymentMethods(
  orderId: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PaymentMethodsForOrderGet200Response>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `string` | Template, Required | Order to retrieve the payment methods that the buyer has available to pay for it with.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### cpdIssuedJWT

`buyer`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PaymentMethodsForOrderGet200Response`](../../doc/models/payment-methods-for-order-get-200-response.md).

## Example Usage

```ts
const orderId = 'ord_s5raFzPCU3yqlVJiTcI7FN';

try {
  const response = await paymentMethodsApi.ordersGetPaymentMethods(orderId);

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
  "availablePaymentMethods": [
    "CARD"
  ],
  "cardMethodConfiguration": {
    "supportedSchemes": [
      {
        "scheme": "VISA",
        "configuration": {
          "securityCode": {
            "digits": 3,
            "required": true
          },
          "cardNumber": {
            "minimumDigits": 16,
            "maximumDigits": 19,
            "visualFormats": {
              "16": "4,4,4,4",
              "19": "4,4,4,3"
            },
            "binRanges": "https://api.cellpointdigital.com/storage/binRanges/VISA/VISA-1691574983.csv",
            "luhnVerifiable": true
          }
        }
      },
      {
        "scheme": "MASTERCARD",
        "configuration": {
          "securityCode": {
            "digits": 3,
            "required": true
          },
          "cardNumber": {
            "minimumDigits": 16,
            "maximumDigits": 16,
            "visualFormats": {
              "16": "4,4,4,4"
            },
            "binRanges": "https://api.cellpointdigital.com/storage/binRanges/MASTERCARD/MASTERCARD-1691574983.csv",
            "luhnVerifiable": true
          }
        }
      }
    ],
    "requiredFields": [
      "CARD_NUMBER",
      "CARDHOLDER_FULL_NAME",
      "CARD_NUMBER",
      "CARD_SECURITY_CODE",
      "CARD_EXPIRY",
      "ADDRESS_STREET",
      "ADDRESS_LOCALITY",
      "ADDRESS_REGION",
      "ADDRESS_POSTAL_CODE",
      "ADDRESS_COUNTRY"
    ],
    "maxSplits": 1
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemError`](../../doc/models/problem-error.md) |


# Orders-Search-Vouchers

Returns a list of available vouchers matching the search criteria.

```ts
async ordersSearchVouchers(
  body?: SearchVouchersRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PaymentMethodsSearchVouchersPost200Response>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchVouchersRequest \| undefined`](../../doc/models/search-vouchers-request.md) | Body, Optional | Request body containing the search criteria. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### cpdIssuedJWT

`buyer`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PaymentMethodsSearchVouchersPost200Response`](../../doc/models/payment-methods-search-vouchers-post-200-response.md).

## Example Usage

```ts
const body: SearchVouchersRequest = {
  owners: [
    {
      givenName: 'John',
      familyName: 'Doe',
    }
  ],
  issuer: 'SWAV_PAYMENT_GATEWAY',
  voucherType: VoucherType.Vtc,
  merchantOrderReference: 'QNDNX12',
};

try {
  const response = await paymentMethodsApi.ordersSearchVouchers(body);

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
  "vouchers": []
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemError`](../../doc/models/problem-error.md) |

