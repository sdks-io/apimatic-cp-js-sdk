# Transactions

Manages Transactions created to pay for Orders.

```ts
const transactionsApi = new TransactionsApi(client);
```

## Class Name

`TransactionsApi`

## Methods

* [Authorize](../../doc/controllers/transactions.md#authorize)
* [Order-Refund](../../doc/controllers/transactions.md#order-refund)
* [Transaction-Retry-Failed-Refund](../../doc/controllers/transactions.md#transaction-retry-failed-refund)
* [Transaction-Retry-Refund](../../doc/controllers/transactions.md#transaction-retry-refund)
* [Transaction-Close-Refund](../../doc/controllers/transactions.md#transaction-close-refund)
* [Transaction-Capture](../../doc/controllers/transactions.md#transaction-capture)
* [Transaction-Cancel](../../doc/controllers/transactions.md#transaction-cancel)
* [Transaction-Close](../../doc/controllers/transactions.md#transaction-close)
* [Action-Completed](../../doc/controllers/transactions.md#action-completed)
* [Post-Auth-Fraud-Check](../../doc/controllers/transactions.md#post-auth-fraud-check)
* [Payments](../../doc/controllers/transactions.md#payments)


# Authorize

Authorize a payment for an order.

A `payment instrument` (specific instance of a payment method) must be specified.

```ts
async authorize(
  orderId: string,
  idempotencyKey?: string,
  body?: Authorization,
  requestOptions?: RequestOptions
): Promise<ApiResponse<AuthorizeOrderByIdPost201Response>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `string` | Template, Required | Order to authorize a payment against.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `idempotencyKey` | `string \| undefined` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`Authorization \| undefined`](../../doc/models/authorization.md) | Body, Optional | Request body containing the payment details. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### cpdIssuedJWT

`payments:write`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`AuthorizeOrderByIdPost201Response`](../../doc/models/authorize-order-by-id-post-201-response.md).

## Example Usage

```ts
const orderId = 'ord_s5raFzPCU3yqlVJiTcI7FN';

const idempotencyKey = '37ca9c97-d1d1-4c62-89e8-706891a563ed';

const body: Authorization = {
  paymentInstrument: {
    method: PaymentMethod.Card,
    card: {
      token: 'ctk_1234567890123456jhdg35',
      scheme: 'VISA',
      cardholderFullName: 'Jane Doe',
    },
    billingAddress: {
      streetAddress1: '123 Main Street',
      postalCode: '94107',
      country: 'US',
      locality: 'San Francisco',
      region: 'CA',
    },
    phone: {
      phoneNumber: '5555555555',
      phoneCountryCode: '+1',
    },
  },
  hasAcceptedTermsAndConditions: true,
  amount: {
    currency: 'USD',
    value: BigInt(1000),
  },
  custom: {
    'property1': 'value1'
  },
};

try {
  const response = await transactionsApi.authorize(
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemError`](../../doc/models/problem-error.md) |


# Order-Refund

Refund an order.

This API call will refund money for the transaction(s) on an order.

```ts
async orderRefund(
  orderId: string,
  idempotencyKey?: string,
  body?: RefundRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<unknown | undefined>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `string` | Template, Required | ...<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `idempotencyKey` | `string \| undefined` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`RefundRequest \| undefined`](../../doc/models/refund-request.md) | Body, Optional | Request body containing the refund details. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### cpdIssuedJWT

`orders:write`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type `unknown`.

## Example Usage

```ts
const orderId = 'ord_s5raFzPCU3yqlVJiTcI7FN';

const idempotencyKey = '37ca9c97-d1d1-4c62-89e8-706891a563ed';

const body: RefundRequest = {
  refundType: RefundType.Full,
  amount: {
    currency: 'USD',
    value: BigInt(10000),
  },
  reason: {
    code: 'FULL_REFUND',
    description: 'Customer requested a full refund for order #12345',
  },
  channel: 'AZH',
  note: 'Customer requested a full refund for order #12345',
  custom: {
    'internal_reason_code': { 'value': '12345', 'description': 'Reason code provided by the merchant' }
  },
};

try {
  const response = await transactionsApi.orderRefund(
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemError`](../../doc/models/problem-error.md) |


# Transaction-Retry-Failed-Refund

Retries a refund transaction with the given transaction id.

```ts
async transactionRetryFailedRefund(
  refundId: string,
  idempotencyKey?: string,
  body?: PaymentsV1RefundsRetryFailedRefundsRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<RetryRefundResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `refundId` | `string` | Template, Required | Refund transaction the retry is being performed on.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |
| `idempotencyKey` | `string \| undefined` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`PaymentsV1RefundsRetryFailedRefundsRequest \| undefined`](../../doc/models/payments-v1-refunds-retry-failed-refunds-request.md) | Body, Optional | Refund retry request body. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### cpdIssuedJWT

`refunds:write`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`RetryRefundResponse`](../../doc/models/retry-refund-response.md).

## Example Usage

```ts
const refundId = 'pay_s5raFzPCU3yqlVJiTcI7FN';

const idempotencyKey = '37ca9c97-d1d1-4c62-89e8-706891a563ed';

const body: PaymentsV1RefundsRetryFailedRefundsRequest = {
  note: 'Retrying refund due to previous failure',
};

try {
  const response = await transactionsApi.transactionRetryFailedRefund(
    refundId,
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemError`](../../doc/models/problem-error.md) |
| 401 | Authorization Required | `ApiError` |
| 403 | Forbidden | [`ProblemError`](../../doc/models/problem-error.md) |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemError`](../../doc/models/problem-error.md) |
| 500 | Internal Server Error | [`ProblemError`](../../doc/models/problem-error.md) |
| 502 | Bad Gateway | `ApiError` |
| 503 | Service Unavailable | `ApiError` |


# Transaction-Retry-Refund

Retries a refund transaction with the given transaction id.

```ts
async transactionRetryRefund(
  orderId: string,
  refundId: string,
  idempotencyKey?: string,
  body?: PaymentsV1OrdersPaymentsRetryFailedRefundsRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<RetryRefundResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `string` | Template, Required | ...<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `refundId` | `string` | Template, Required | Refund transaction the retry is being performed on.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |
| `idempotencyKey` | `string \| undefined` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`PaymentsV1OrdersPaymentsRetryFailedRefundsRequest \| undefined`](../../doc/models/payments-v1-orders-payments-retry-failed-refunds-request.md) | Body, Optional | Refund retry request body. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### cpdIssuedJWT

`refunds:write`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`RetryRefundResponse`](../../doc/models/retry-refund-response.md).

## Example Usage

```ts
const orderId = 'ord_s5raFzPCU3yqlVJiTcI7FN';

const refundId = 'pay_s5raFzPCU3yqlVJiTcI7FN';

const idempotencyKey = '37ca9c97-d1d1-4c62-89e8-706891a563ed';

const body: PaymentsV1OrdersPaymentsRetryFailedRefundsRequest = {
  note: 'Retrying refund due to previous failure',
};

try {
  const response = await transactionsApi.transactionRetryRefund(
    orderId,
    refundId,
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemError`](../../doc/models/problem-error.md) |
| 401 | Authorization Required | `ApiError` |
| 403 | Forbidden | [`ProblemError`](../../doc/models/problem-error.md) |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemError`](../../doc/models/problem-error.md) |
| 500 | Internal Server Error | [`ProblemError`](../../doc/models/problem-error.md) |
| 502 | Bad Gateway | `ApiError` |
| 503 | Service Unavailable | `ApiError` |


# Transaction-Close-Refund

Close the refund transaction that has previously failed to avoid its stagnation in review pools.

```ts
async transactionCloseRefund(
  refundId: string,
  idempotencyKey?: string,
  body?: PaymentsV1RefundsClosuresRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CloseRefundResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `refundId` | `string` | Template, Required | Refund transaction the refund closure is being performed on.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |
| `idempotencyKey` | `string \| undefined` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`PaymentsV1RefundsClosuresRequest \| undefined`](../../doc/models/payments-v1-refunds-closures-request.md) | Body, Optional | Refund closure request body. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### cpdIssuedJWT

`refunds:close`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CloseRefundResponse`](../../doc/models/close-refund-response.md).

## Example Usage

```ts
const refundId = 'pay_s5raFzPCU3yqlVJiTcI7FN';

const idempotencyKey = '37ca9c97-d1d1-4c62-89e8-706891a563ed';

const body: PaymentsV1RefundsClosuresRequest = {
  note: 'Closing the refund',
};

try {
  const response = await transactionsApi.transactionCloseRefund(
    refundId,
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemError`](../../doc/models/problem-error.md) |
| 401 | Authorization Required | `ApiError` |
| 403 | Forbidden | [`ProblemError`](../../doc/models/problem-error.md) |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemError`](../../doc/models/problem-error.md) |
| 500 | Internal Server Error | [`ProblemError`](../../doc/models/problem-error.md) |
| 502 | Bad Gateway | `ApiError` |
| 503 | Service Unavailable | `ApiError` |


# Transaction-Capture

Manually retry a failed capture of a transaction.

```ts
async transactionCapture(
  orderId: string,
  transactionId: string,
  idempotencyKey?: string,
  body?: Capture,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CapturePaymentResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `string` | Template, Required | ...<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `transactionId` | `string` | Template, Required | Transaction the capture is being performed on.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |
| `idempotencyKey` | `string \| undefined` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`Capture \| undefined`](../../doc/models/capture.md) | Body, Optional | Capture request body. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### cpdIssuedJWT

`payments:capture`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CapturePaymentResponse`](../../doc/models/capture-payment-response.md).

## Example Usage

```ts
const orderId = 'ord_s5raFzPCU3yqlVJiTcI7FN';

const transactionId = 'pay_s5raFzPCU3yqlVJiTcI7FN';

const idempotencyKey = '37ca9c97-d1d1-4c62-89e8-706891a563ed';

const body: Capture = {
  captureAmount: {
    currency: 'USD',
    value: BigInt(101),
  },
  note: 'This is a note about the capture.',
};

try {
  const response = await transactionsApi.transactionCapture(
    orderId,
    transactionId,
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemError`](../../doc/models/problem-error.md) |
| 401 | Authorization Required | `ApiError` |
| 403 | Forbidden | [`ProblemError`](../../doc/models/problem-error.md) |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemError`](../../doc/models/problem-error.md) |
| 500 | Internal Server Error | [`ProblemError`](../../doc/models/problem-error.md) |
| 502 | Bad Gateway | `ApiError` |
| 503 | Service Unavailable | `ApiError` |


# Transaction-Cancel

Manually retry a failed cancellation of a transaction.

```ts
async transactionCancel(
  orderId: string,
  transactionId: string,
  idempotencyKey?: string,
  body?: Cancel,
  requestOptions?: RequestOptions
): Promise<ApiResponse<CancelledPaymentTransactions>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `string` | Template, Required | Order associated with transaction.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `transactionId` | `string` | Template, Required | Transaction to cancel.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |
| `idempotencyKey` | `string \| undefined` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`Cancel \| undefined`](../../doc/models/cancel.md) | Body, Optional | Request body containing the cancellation details. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### cpdIssuedJWT

`payments:cancel`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`CancelledPaymentTransactions`](../../doc/models/cancelled-payment-transactions.md).

## Example Usage

```ts
const orderId = 'ord_s5raFzPCU3yqlVJiTcI7FN';

const transactionId = 'pay_s5raFzPCU3yqlVJiTcI7FN';

const idempotencyKey = '37ca9c97-d1d1-4c62-89e8-706891a563ed';

const body: Cancel = {
  note: 'This is a note about the cancel.',
  custom: {
    'property1': 'value1'
  },
};

try {
  const response = await transactionsApi.transactionCancel(
    orderId,
    transactionId,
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemError`](../../doc/models/problem-error.md) |


# Transaction-Close

Close the transaction that has previously failed to avoid its stagnation in review pools.

```ts
async transactionClose(
  orderId: string,
  transactionId: string,
  idempotencyKey?: string,
  body?: Close,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ClosedPaymentTransactions>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `string` | Template, Required | Order associated with transaction.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `transactionId` | `string` | Template, Required | Transaction to close.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |
| `idempotencyKey` | `string \| undefined` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`Close \| undefined`](../../doc/models/close.md) | Body, Optional | Request body containing the cancellation details. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### cpdIssuedJWT

`payments:close`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ClosedPaymentTransactions`](../../doc/models/closed-payment-transactions.md).

## Example Usage

```ts
const orderId = 'ord_s5raFzPCU3yqlVJiTcI7FN';

const transactionId = 'pay_s5raFzPCU3yqlVJiTcI7FN';

const idempotencyKey = '37ca9c97-d1d1-4c62-89e8-706891a563ed';

const body: Close = {
  note: 'This is a note about the closure.',
  custom: {
    'property1': 'value1'
  },
};

try {
  const response = await transactionsApi.transactionClose(
    orderId,
    transactionId,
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

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemError`](../../doc/models/problem-error.md) |


# Action-Completed

Notify the backend that an action has been completed.

```ts
async actionCompleted(
  orderId: string,
  transactionId: string,
  idempotencyKey?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<ActionCompletionResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `string` | Template, Required | Order the action completion is being performed on.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `transactionId` | `string` | Template, Required | Transaction the action completion is being performed on.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |
| `idempotencyKey` | `string \| undefined` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### cpdIssuedJWT

`buyer`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`ActionCompletionResponse`](../../doc/models/action-completion-response.md).

## Example Usage

```ts
const orderId = 'ord_s5raFzPCU3yqlVJiTcI7FN';

const transactionId = 'pay_s5raFzPCU3yqlVJiTcI7FN';

const idempotencyKey = '37ca9c97-d1d1-4c62-89e8-706891a563ed';

try {
  const response = await transactionsApi.actionCompleted(
    orderId,
    transactionId,
    idempotencyKey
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


# Post-Auth-Fraud-Check

This triggers post auth fraud check for a given order. Note that the transactions of the order
should have last fraud event as FraudPreAuthCheckTechnicalErrorEvent

```ts
async postAuthFraudCheck(
  orderId: string,
  idempotencyKey?: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `orderId` | `string` | Template, Required | Order to trigger post auth fraud check for.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `idempotencyKey` | `string \| undefined` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### cpdIssuedJWT

`orders:retry_fraud`, `review_pool:postauth_fraud_retry`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const orderId = 'ord_s5raFzPCU3yqlVJiTcI7FN';

const idempotencyKey = '37ca9c97-d1d1-4c62-89e8-706891a563ed';

try {
  const response = await transactionsApi.postAuthFraudCheck(
    orderId,
    idempotencyKey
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
| 403 | Forbidden | [`ProblemError`](../../doc/models/problem-error.md) |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemError`](../../doc/models/problem-error.md) |
| 500 | Internal Server Error | [`ProblemError`](../../doc/models/problem-error.md) |
| 502 | Bad Gateway | `ApiError` |
| 503 | Service Unavailable | `ApiError` |


# Payments

Triggers reconciliation for a specific payment method.

```ts
async payments(
  transactionId: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `transactionId` | `string` | Template, Required | Transaction the that we want to trigger reconciliation for.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^(pay\|rfd\|pyo)_[a-zA-Z0-9]{22}$` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### cpdIssuedJWT

`payments:capture_reconcile`, `refunds:refund_reconcile`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const transactionId = 'pay_s5raFzPCU3yqlVJiTcI7FN';

try {
  const response = await transactionsApi.payments(transactionId);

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
| 404 | Resource Not Found | `ApiError` |

