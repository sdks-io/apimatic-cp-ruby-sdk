
# Completion Redirect

*This model accepts additional fields of type Object.*

## Structure

`CompletionRedirect`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `success_url` | `String` | Required | Url that buyer should be redirected to, after successfully paying for the order. |
| `cancel_url` | `String` | Required | Url that buyer should be redirected to, after cancelling the order. |
| `failure_url` | `String` | Required | Url that buyer should be redirected to, after a failure in paying for the order. |
| `additional_properties` | `Hash[String, Object]` | Optional | - |

## Example (as JSON)

```json
{
  "successUrl": "https://merchant-site.com/payments/success",
  "cancelUrl": "https://merchant-site.com/payments/cancel",
  "failureUrl": "https://merchant-site.com/payments/failure",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

