
# Vehicle

A vehicle that is being rented from an automobile rental company.

*This model accepts additional fields of type unknown.*

## Structure

`Vehicle`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `description` | `string` | Required | - |
| `vehicleType` | `string \| undefined` | Optional | - |
| `manufacturer` | `string \| undefined` | Optional | - |
| `model` | `string \| undefined` | Optional | - |
| `numDoors` | `number \| undefined` | Optional | Number of doors the vehicle has. |
| `passengerCapacity` | `number \| undefined` | Optional | Number of passengers (excluding driver) that the vehicle can hold.<br><br>> Example: A four seat car can hold 3 passengers.<br><br>**Constraints**: `>= 0`, `<= 100` |
| `airconditioned` | `boolean \| undefined` | Optional | If vehicle has air conditioning. |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "description": "Standard-Sized SUV",
  "vehicleType": "SUV",
  "manufacturer": "Ford",
  "model": "Explorer",
  "numDoors": 5,
  "passengerCapacity": 5,
  "airconditioned": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

