
# Note Request

Request object for creating a note.

*This model accepts additional fields of type unknown.*

## Structure

`NoteRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `entityId` | `string` | Required | Unique identifier of whatever ID we decide to use. |
| `entityType` | `string` | Required | Type of the ID that's connected to the note. |
| `text` | `string` | Required | The text of the note. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "entityId": "ord_1234567890",
  "entityType": "TRANSACTION_EVENT",
  "text": "This is a note about the transaction.",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

