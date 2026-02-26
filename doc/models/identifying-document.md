
# Identifying Document

Documents that identify an individual.

*This model accepts additional fields of type unknown.*

## Structure

`IdentifyingDocument`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`IdentifyingDocumentType`](../../doc/models/identifying-document-type.md) | Required | Identification document types. |
| `number` | `string` | Required | Identification number.<br><br>**Constraints**: *Maximum Length*: `100` |
| `description` | `string \| undefined` | Optional | Optional description or more information about the document. |
| `issuingCountry` | `string \| undefined` | Optional | Country where identifying document was issued.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^[A-Z]{2}$` |
| `issuingAuthority` | `string \| undefined` | Optional | Authority that issued the identifying document. |
| `nationality` | `string \| undefined` | Optional | Country that person belongs to via origin, birth, or naturalization.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^[A-Z]{2}$` |
| `placeOfBirth` | `string \| undefined` | Optional | - |
| `issueDate` | `string \| undefined` | Optional | Issue date of identifying document.<br><br>Format ISO-8601: YYYY-MM-DD |
| `expiryDate` | `string \| undefined` | Optional | Expiry date of identification.<br><br>Format ISO-8601: YYYY-MM-DD |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "type": "PASSPORT",
  "number": "010101011",
  "description": "Description for the document",
  "issuingCountry": "US",
  "issuingAuthority": "United States Department of State",
  "nationality": "US",
  "placeOfBirth": "NEW YORK, U.S.A.",
  "issueDate": "2000-01-01",
  "expiryDate": "2099-12-31",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

