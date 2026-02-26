# Authentication

CellPoint Digital's REST APIs use [OAuth 2.0](https://oauth.net/2/), via the [Private Key JWT flow](https://oauth.net/private-key-jwt/).

```ruby
authentication_api = client.authentication
```

## Class Name

`AuthenticationApi`


# Get-Access-Token

Retrieve an Access Token for desired scope using Private Key JWT Flow.

Prerequisites for Private Key JWT Flow:

1. CellPoint must be configured to use merchant's `jwks` (JSON Web Key Set) endpoint to validate Private JWT.

***Flow Diagram***

![diagram_001](media/diagram_001.png)

For more details, see Authorizations for this endpoint below:

```ruby
def get_access_token(grant_type: nil,
                     client_assertion_type: nil,
                     client_id: nil,
                     audience: nil,
                     scope: nil,
                     client_assertion: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `grant_type` | `String` | Form, Optional | The type of grant requested. This must be `client_credentials`. |
| `client_assertion_type` | `String` | Form, Optional | The type of client assertion. This must be `urn:ietf:params:oauth:client-assertion-type:jwt-bearer`. |
| `client_id` | `String` | Form, Optional | The client ID, as provided by Cellpoint. |
| `audience` | [`Audience`](../../doc/models/audience.md) | Form, Optional | The intended audience for the client assertion. |
| `scope` | `String` | Form, Optional | The requested permissions for the client. A space separated list of permissions. |
| `client_assertion` | `String` | Form, Optional | A JWT signed by the caller. The JWT must contain the following claims:<br><br>- `iss`: The client ID, as provided by Cellpoint.<br>- `sub`: The client ID, as provided by Cellpoint.<br>- `aud`: The appropriate auth server, example: https://auth.api.test.cellpoint.app/ |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`TokenPost200Response`](../../doc/models/token-post-200-response.md).

## Example Usage

```ruby
grant_type = 'client_credentials'

client_assertion_type = 'urn:ietf:params:oauth:client-assertion-type:jwt-bearer'

client_id = 'abc93563'

scope = 'orders:read orders:write'

client_assertion = 'jA0ECQMCTVKoHxyVGNv/0sBIAdiFWGx4'

result = authentication_api.get_access_token(
  grant_type: grant_type,
  client_assertion_type: client_assertion_type,
  client_id: client_id,
  scope: scope,
  client_assertion: client_assertion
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

