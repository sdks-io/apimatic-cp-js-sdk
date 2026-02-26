# Bulk

Manage bulk orders

```ts
const bulkApi = new BulkApi(client);
```

## Class Name

`BulkApi`

## Methods

* [Get-Bulk-by-Id](../../doc/controllers/bulk.md#get-bulk-by-id)
* [Trigger-Bulk](../../doc/controllers/bulk.md#trigger-bulk)


# Get-Bulk-by-Id

Get summary information about a bulk.

```ts
async getBulkById(
  bulkId: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<Summary>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bulkId` | `string` | Template, Required | Bulk to retrieve<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^blk_[a-zA-Z0-9]{22}$` |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### cpdIssuedJWT

`payments:bulk`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`Summary`](../../doc/models/summary.md).

## Example Usage

```ts
const bulkId = 'blk_s5raFzPCU3yqlVJiTcI7FN';

try {
  const response = await bulkApi.getBulkById(bulkId);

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
  "results": [
    {
      "action": {
        "transactionId": "pay_s5raFzPCU3yqlVJiTcI7FN",
        "orderId": "ord_8f3k2j1h4l6m7n8o9p0qrs",
        "amount": {
          "currency": "USD",
          "value": 10000
        },
        "type": "CAPTURE"
      },
      "status": "SUCCEEDED"
    },
    {
      "action": {
        "transactionId": "rfd_7g6h5j4k3l2m1n0o9p8qrs",
        "orderId": "ord_1a2b3c4d5e6f7g8h9i0jkl",
        "amount": {
          "currency": "USD",
          "value": 5000
        },
        "type": "REFUND"
      },
      "status": "FAILED"
    }
  ]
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


# Trigger-Bulk

Trigger a bulk.

```ts
async triggerBulk(
  request: TriggerBulkRequest,
  requestOptions?: RequestOptions
): Promise<ApiResponse<PaymentsV1BulksResponse>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `request` | [`TriggerBulkRequest`](../../doc/models/trigger-bulk-request.md) | Query, Required | Bulk request to trigger. |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Requires scope

### cpdIssuedJWT

`payments:bulk`, `payments:cancel`, `payments:capture`, `refunds:refund`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `result` property of this instance returns the response data which is of type [`PaymentsV1BulksResponse`](../../doc/models/payments-v1-bulks-response.md).

## Example Usage

```ts
const request: TriggerBulkRequest = {
  bulkActions: [
    {
      transactionId: 'txn_abc123',
      orderId: 'ord_def456',
      amount: {
        currency: 'USD',
        value: BigInt(10000),
      },
      type: Type4.Capture,
    },
    {
      transactionId: 'txn_ghi789',
      orderId: 'ord_jkl012',
      amount: {
        currency: 'USD',
        value: BigInt(5000),
      },
      type: Type4.Refund,
    }
  ],
};

try {
  const response = await bulkApi.triggerBulk(request);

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
  "id": "blk_s5raFzPCU3yqlVJiTcI7FN"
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

