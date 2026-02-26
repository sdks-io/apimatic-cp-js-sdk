
# Note

Represents a note associated with a specific entity, such as a transaction or order.

*This model accepts additional fields of type unknown.*

## Structure

`Note`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Required | Unique identifier for the note. |
| `entityType` | `string` | Required | Type of the entity associated with the note, such as "PAYMENT_EVENT" or "ORDER". |
| `entityId` | `string` | Required | Unique identifier of the entity associated with the note, such as an order or transaction. |
| `text` | `string` | Required | The text content of the note. |
| `createdAt` | `string` | Required | The date and time when the note was created. |
| `createdBy` | `string` | Required | Identifier of the user or system that created the note. |
| `actionType` | `string \| undefined` | Optional | Type of action associated with the note, such as "CREATE", "UPDATE", or "DELETE". |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "id": "not_s5raFzPCU3yqlVJiTcI7FN",
  "entityType": "PAYMENT_EVENT",
  "entityId": "ord_s5raFzPCU3yqlVJiTcI7FN",
  "text": "This is a note about the transaction.",
  "createdAt": "02/03/2023 12:22:22",
  "createdBy": "abiodun.alugbin@cellpointmobile.com",
  "actionType": "Cancel",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

