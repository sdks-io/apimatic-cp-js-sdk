
# Informational Price Row

Row to show for informational pricing.

*This model accepts additional fields of type unknown.*

## Structure

`InformationalPriceRow`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `title` | `string` | Required | Text to show the buyer, informing them of the title informational price row. |
| `amount` | [`Amount`](../../doc/models/amount.md) | Required | The amount an item costs. |
| `amountDescriptor` | `string \| undefined` | Optional | Optional descriptor that should appear with the amount.<br><br>This descriptor may not be available everywhere, depending on the design of the page. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "title": "US Transportation Tax",
  "amount": {
    "currency": "USD",
    "value": 101,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "amountDescriptor": "x3 Passengers",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

