# Payment Methods

```ruby
payment_methods_api = client.payment_methods
```

## Class Name

`PaymentMethodsApi`

## Methods

* [Orders-Get-Payment-Methods](../../doc/controllers/payment-methods.md#orders-get-payment-methods)
* [Orders-Search-Vouchers](../../doc/controllers/payment-methods.md#orders-search-vouchers)


# Orders-Get-Payment-Methods

Gets the payment methods available for a given order id.

```ruby
def orders_get_payment_methods(order_id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order_id` | `String` | Template, Required | Order to retrieve the payment methods that the buyer has available to pay for it with.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |

## Requires scope

### cpdIssuedJWT

`buyer`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PaymentMethodsForOrderGet200Response`](../../doc/models/payment-methods-for-order-get-200-response.md).

## Example Usage

```ruby
order_id = 'ord_s5raFzPCU3yqlVJiTcI7FN'

result = payment_methods_api.orders_get_payment_methods(order_id)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Example Response *(as JSON)*

```json
{
  "availablePaymentMethods": [
    "CARD"
  ],
  "cardMethodConfiguration": {
    "supportedSchemes": [
      {
        "scheme": "VISA",
        "configuration": {
          "securityCode": {
            "digits": 3,
            "required": true
          },
          "cardNumber": {
            "minimumDigits": 16,
            "maximumDigits": 19,
            "visualFormats": {
              "16": "4,4,4,4",
              "19": "4,4,4,3"
            },
            "binRanges": "https://api.cellpointdigital.com/storage/binRanges/VISA/VISA-1691574983.csv",
            "luhnVerifiable": true
          }
        }
      },
      {
        "scheme": "MASTERCARD",
        "configuration": {
          "securityCode": {
            "digits": 3,
            "required": true
          },
          "cardNumber": {
            "minimumDigits": 16,
            "maximumDigits": 16,
            "visualFormats": {
              "16": "4,4,4,4"
            },
            "binRanges": "https://api.cellpointdigital.com/storage/binRanges/MASTERCARD/MASTERCARD-1691574983.csv",
            "luhnVerifiable": true
          }
        }
      }
    ],
    "requiredFields": [
      "CARD_NUMBER",
      "CARDHOLDER_FULL_NAME",
      "CARD_NUMBER",
      "CARD_SECURITY_CODE",
      "CARD_EXPIRY",
      "ADDRESS_STREET",
      "ADDRESS_LOCALITY",
      "ADDRESS_REGION",
      "ADDRESS_POSTAL_CODE",
      "ADDRESS_COUNTRY"
    ],
    "maxSplits": 1
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |


# Orders-Search-Vouchers

Returns a list of available vouchers matching the search criteria.

```ruby
def orders_search_vouchers(body: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`SearchVouchersRequest`](../../doc/models/search-vouchers-request.md) | Body, Optional | Request body containing the search criteria. |

## Requires scope

### cpdIssuedJWT

`buyer`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PaymentMethodsSearchVouchersPost200Response`](../../doc/models/payment-methods-search-vouchers-post-200-response.md).

## Example Usage

```ruby
body = SearchVouchersRequest.new(
  owners: [
    PersonName.new(
      given_name: 'John',
      family_name: 'Doe'
    )
  ],
  issuer: 'SWAV_PAYMENT_GATEWAY',
  voucher_type: VoucherType::VTC,
  merchant_order_reference: 'QNDNX12'
)

result = payment_methods_api.orders_search_vouchers(body: body)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Example Response *(as JSON)*

```json
{
  "vouchers": []
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |

