
# Problem Error

The Problem Details JSON Object [[RFC7807](https://tools.ietf.org/html/rfc7807)].

*This model accepts additional fields of type unknown.*

## Structure

`ProblemError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | `string \| undefined` | Optional | A URI reference [[RFC3986](https://tools.ietf.org/html/rfc3986)] that identifies the problem type. It should provide human-readable documentation for the problem type. When this member is not present, its value is assumed to be "about:blank". |
| `title` | `string \| undefined` | Optional | A short, human-readable summary of the problem type. It SHOULD NOT change from occurrence to occurrence of the problem, except for purposes of localization. |
| `status` | `number \| undefined` | Optional | The HTTP status code.<br><br>**Constraints**: `>= 400`, `<= 599` |
| `detail` | `string \| undefined` | Optional | A human-readable explanation specific to this occurrence of the problem. |
| `instance` | `string \| undefined` | Optional | A URI reference that identifies the specific occurrence of the problem.  It may or may not yield further information if dereferenced. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "type": "https://example.com/probs/out-of-credit",
  "title": "You do not have enough credit.",
  "status": 400,
  "detail": "Your current balance is 30, but that costs 50.",
  "instance": "/account/12345/msgs/abc",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

