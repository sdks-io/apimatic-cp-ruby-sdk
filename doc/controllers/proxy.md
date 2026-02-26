# Proxy

Transmit card data to third parties

```ruby
proxy_api = client.proxy
```

## Class Name

`ProxyApi`


# Document-Proxy

A client can use this endpoint to transmit card data to a third party. The third party can then use the card data to process a payment on behalf of the client.

The client is never in possession of the card data. The third party is responsible for the security of the card data.

Third parties must be registered with Cellpoint and configured to receive card data from the client.

The client must have a valid access token to use this endpoint.

```ruby
def document_proxy(target_host,
                   target_endpoint,
                   target_authentication,
                   target_json_path_card_number,
                   target_json_path_expiry_date,
                   target_json_path_security_code,
                   body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `target_host` | `String` | Header, Required | Host where the request will be forwarded. Must have been previously registered with Cellpoint. |
| `target_endpoint` | `String` | Header, Required | Endpoint where the request will be forwarded. |
| `target_authentication` | `String` | Header, Required | Contains a token which will be used to authenticate the request to the target server. |
| `target_json_path_card_number` | `String` | Header, Required | Contains the JSON Path of the PAN field in the request. In the body, this field should contain the Cellpoint generated token which is associated with the card data. |
| `target_json_path_expiry_date` | `String` | Header, Required | Contains the JSON Path of the expiry date field in the request. |
| `target_json_path_security_code` | `String` | Header, Required | Contains the JSON Path of the security code field in the request. |
| `body` | `Object` | Body, Required | The request body must be a JSON object. The object will be forwarded to the target server, with the paths specified in the headers replaced with the card data. |

## Requires scope

### cpdIssuedJWT

`document-proxy`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ruby
target_host = 'https://api.example.com'

target_endpoint = '/purchase/v5'

target_authentication = 'eyJhbGciOiJ'

target_json_path_card_number = '$.purchaseRequest.paymentDetails.cardDetails.cardNumber'

target_json_path_expiry_date = '$.purchaseRequest.paymentDetails.cardDetails.expiryDate'

target_json_path_security_code = '$.purchaseRequest.paymentDetails.cardDetails.securityCode'

body = { 'purchaseRequest' => { 'paymentDetails' => { 'cardDetails' => { 'cardNumber' => 'cpd_token_abc123def456', 'expiryDate' => '1220' } } } }

result = proxy_api.document_proxy(
  target_host,
  target_endpoint,
  target_authentication,
  target_json_path_card_number,
  target_json_path_expiry_date,
  target_json_path_security_code,
  body
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 401 | Authorization Required | `APIException` |
| 404 | Resource Not Found | `APIException` |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 500 | Internal Server Error | [`ProblemException`](../../doc/models/problem-exception.md) |
| 502 | Bad Gateway | `APIException` |
| 503 | Service Unavailable | `APIException` |

