
# Completion Redirect

*This model accepts additional fields of type unknown.*

## Structure

`CompletionRedirect`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `successUrl` | `string` | Required | Url that buyer should be redirected to, after successfully paying for the order. |
| `cancelUrl` | `string` | Required | Url that buyer should be redirected to, after cancelling the order. |
| `failureUrl` | `string` | Required | Url that buyer should be redirected to, after a failure in paying for the order. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "successUrl": "https://merchant-site.com/payments/success",
  "cancelUrl": "https://merchant-site.com/payments/cancel",
  "failureUrl": "https://merchant-site.com/payments/failure",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

