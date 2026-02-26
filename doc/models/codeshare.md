
# Codeshare

Information about codesharing agreement for this flight.

*This model accepts additional fields of type unknown.*

## Structure

`Codeshare`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `operatingCarrier` | [`Carrier \| undefined`](../../doc/models/carrier.md) | Optional | Details of the carrier for this leg of the trip. |
| `operatingFlightNumber` | `string \| undefined` | Optional | Number assigned to this individual flight<br><br>**Constraints**: *Minimum Length*: `1`, *Maximum Length*: `7`, *Pattern*: `^[a-zA-Z0-9]{1,7}$` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "operatingFlightNumber": "BA98",
  "operatingCarrier": {
    "code": "code8",
    "name": "name0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

