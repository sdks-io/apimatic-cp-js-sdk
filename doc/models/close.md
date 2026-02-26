
# Close

Contains the closure request object.

*This model accepts additional fields of type unknown.*

## Structure

`Close`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `note` | `string \| undefined` | Optional | Note to be added to the transaction. |
| `custom` | `Record<string, string> \| undefined` | Optional | Custom data to attach to the closure request for tracking and analytical reasons by a merchant.<br><br>**No sensitive data should ever be passed in custom fields.**<br><br>> Note: These properties are not used by CellPoint Digital for any payment processing and will not be passed to any acquirers. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "note": "This is a note about the closure.",
  "custom": {
    "property1": "value1"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

