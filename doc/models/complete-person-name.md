
# Complete Person Name

Full name of an individual.

*This model accepts additional fields of type unknown.*

## Structure

`CompletePersonName`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `givenName` | `string` | Required | Name bestowed upon an individual to differentiate them from other members of a group that share a family name.<br>In the U.S., the first name of a Person. |
| `familyName` | `string` | Required | Name bestowed upon an individual to denote membership in a group or family.<br>In the U.S., the last name of a Person. |
| `middleName` | `string \| undefined` | Optional | Secondary name bestowed upon an individual to differentiate them from others that have the same given name. |
| `namePrefix` | `string \| undefined` | Optional | The portion of a name's full form of address that precedes the name itself. |
| `nameSuffix` | `string \| undefined` | Optional | The portion of a name's full form of address that follows the name itself. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "givenName": "John",
  "familyName": "Smith",
  "middleName": "Francis",
  "namePrefix": "Mr.",
  "nameSuffix": "IV",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

