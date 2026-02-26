
# Vehicle

A vehicle that is being rented from an automobile rental company.

*This model accepts additional fields of type Object.*

## Structure

`Vehicle`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `description` | `String` | Required | - |
| `vehicle_type` | `String` | Optional | - |
| `manufacturer` | `String` | Optional | - |
| `model` | `String` | Optional | - |
| `num_doors` | `Integer` | Optional | Number of doors the vehicle has. |
| `passenger_capacity` | `Integer` | Optional | Number of passengers (excluding driver) that the vehicle can hold.<br><br>> Example: A four seat car can hold 3 passengers.<br><br>**Constraints**: `>= 0`, `<= 100` |
| `airconditioned` | `TrueClass \| FalseClass` | Optional | If vehicle has air conditioning. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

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

