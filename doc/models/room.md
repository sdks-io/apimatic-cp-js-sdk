
# Room

Details of a room

*This model accepts additional fields of type unknown.*

## Structure

`Room`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Required | Unique identifier for the room |
| `roomType` | `string` | Required | Type of room |
| `bedType` | `string` | Required | Type of bed in the room |
| `description` | `string` | Required | Description of the room |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "id": "HH-1234",
  "roomType": "DELUXE",
  "bedType": "KING",
  "description": "Deluxe room with king bed",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

