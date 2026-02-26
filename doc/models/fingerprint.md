
# Fingerprint

Information about the fingerprint.

*This model accepts additional fields of type unknown.*

## Structure

`Fingerprint`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `service` | `string` | Required | - |
| `fingerprint` | `string` | Required | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "service": "Accertify",
  "fingerprint": "0TkowpyjRLZflZwi",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

