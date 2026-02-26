
# Identifying Document

Documents that identify an individual.

*This model accepts additional fields of type Object.*

## Structure

`IdentifyingDocument`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `type` | [`IdentifyingDocumentType`](../../doc/models/identifying-document-type.md) | Required | Identification document types. |
| `number` | `String` | Required | Identification number.<br><br>**Constraints**: *Maximum Length*: `100` |
| `description` | `String` | Optional | Optional description or more information about the document. |
| `issuing_country` | `String` | Optional | Country where identifying document was issued.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^[A-Z]{2}$` |
| `issuing_authority` | `String` | Optional | Authority that issued the identifying document. |
| `nationality` | `String` | Optional | Country that person belongs to via origin, birth, or naturalization.<br><br>**Constraints**: *Minimum Length*: `2`, *Maximum Length*: `2`, *Pattern*: `^[A-Z]{2}$` |
| `place_of_birth` | `String` | Optional | - |
| `issue_date` | `Date` | Optional | Issue date of identifying document.<br><br>Format ISO-8601: YYYY-MM-DD |
| `expiry_date` | `Date` | Optional | Expiry date of identification.<br><br>Format ISO-8601: YYYY-MM-DD |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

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

