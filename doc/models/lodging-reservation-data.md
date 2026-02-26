
# Lodging Reservation Data

Lodging reservation data for the order.

*This model accepts additional fields of type unknown.*

## Structure

`LodgingReservationData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `bookingReference` | `string` | Required | Reference number for the booking.<br><br>MUST match a bookingReference in `IndustryData.LodgingData`.<br><br>**Constraints**: *Minimum Length*: `1` |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "bookingReference": "REF001",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

