# Cards

Manage cards

```ruby
cards_api = client.cards
```

## Class Name

`CardsApi`

## Methods

* [Card-Tokenize](../../doc/controllers/cards.md#card-tokenize)
* [External-Card-Tokenize](../../doc/controllers/cards.md#external-card-tokenize)
* [Card-Scheme-Lookup](../../doc/controllers/cards.md#card-scheme-lookup)


# Card-Tokenize

Tokenize a card to use for a later authorization.

Tokenization is useful to prevent other parts system from having to interact with PCI information.

Tokens are single-use and will expire after 15 minutes.

```ruby
def card_tokenize(order_id,
                  body: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order_id` | `String` | Template, Required | Order to retrieve the payment methods that the buyer has available to pay for it with.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `body` | [`Card`](../../doc/models/card.md) | Body, Optional | Request body containing the card details. |

## Requires scope

### cpdIssuedJWT

`buyer`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`TokenizedCard`](../../doc/models/tokenized-card.md).

## Example Usage

```ruby
order_id = 'ord_abc123kljasds98ds1KJD7'

body = Card.new(
  cardholder_full_name: 'John Francis Smith',
  number: '4761120010000492',
  expiry_month: '11',
  expiry_year: '22',
  security_code: '123'
)

result = cards_api.card_tokenize(
  order_id,
  body: body
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Example Response *(as JSON)*

```json
{
  "token": "ctk_abc123kljasds98ds1KJD7",
  "scheme": "VISA",
  "cardholderFullName": "Jane Doe",
  "maskedNumber": "************4242",
  "displayName": "Visa 4242",
  "billingAddress": {
    "streetAddress1": "123 Main St",
    "locality": "Anytown",
    "region": "CA",
    "postalCode": "12345",
    "country": "US"
  },
  "phone": {
    "phoneNumber": "5551234567",
    "phoneCountryCode": "+1"
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |


# External-Card-Tokenize

Tokenize an externally tokenized data to use for a later authorization.

Tokenization is useful to prevent other parts system from having to interact with PCI information.

Tokens are single-use and will expire after 15 minutes.

Unlike the regular tokenization, this endpoint is used to tokenize data that has already been tokenized by a third party,
such as a payment gateway or a wallet provider. Such data typically billing details too.

This endpoint will return these billing details.

```ruby
def external_card_tokenize(order_id,
                           body: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order_id` | `String` | Template, Required | Order to retrieve the payment methods that the buyer has available to pay for it with.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `body` | [`ExternallyTokenizedCard`](../../doc/models/externally-tokenized-card.md) | Body, Optional | Request body containing the card details. |

## Requires scope

### cpdIssuedJWT

`buyer`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`TokenizedCardWithContactData`](../../doc/models/tokenized-card-with-contact-data.md).

## Example Usage

```ruby
order_id = 'ord_s5raFzPCU3yqlVJiTcI7FN'

body = ExternallyTokenizedCard.new(
  encrypted_card_data: 'eyJlbmMiOiJBMTI4Q0JDLUhTMjU2IiwiYWxnIjoiUlNBLU9BRVAifQ.g1_vaw34y2h...',
  psp: 'FLEX_PAY'
)

result = cards_api.external_card_tokenize(
  order_id,
  body: body
)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Example Response *(as JSON)*

```json
{
  "token": "ctk_abc123kljasds98ds1KJD7",
  "scheme": "VISA",
  "cardholderFullName": "Jane Doe",
  "maskedNumber": "************4242",
  "displayName": "Visa 4242",
  "billingAddress": {
    "streetAddress1": "123 Main St",
    "locality": "Anytown",
    "region": "CA",
    "postalCode": "12345",
    "country": "US"
  },
  "phone": {
    "phoneNumber": "5551234567",
    "phoneCountryCode": "+1"
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |


# Card-Scheme-Lookup

Lookup the card scheme via BIN data.

```ruby
def card_scheme_lookup(body: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`Bin`](../../doc/models/bin.md) | Body, Optional | Request body containing the card BIN. |

## Requires scope

### cpdIssuedJWT

`buyer`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`PaymentsV1SchemesResponse`](../../doc/models/payments-v1-schemes-response.md).

## Example Usage

```ruby
body = Bin.new(
  bin: '123456'
)

result = cards_api.card_scheme_lookup(body: body)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Example Response *(as JSON)*

```json
{
  "cardSchemes": [
    "VISA",
    "UATP"
  ]
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |

