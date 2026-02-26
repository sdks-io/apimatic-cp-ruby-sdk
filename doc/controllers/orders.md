# Orders

Manages Orders created for Buyers to purchase.

```ruby
orders_api = client.orders
```

## Class Name

`OrdersApi`

## Methods

* [Create-Order](../../doc/controllers/orders.md#create-order)
* [Get-Order-by-Id](../../doc/controllers/orders.md#get-order-by-id)
* [Get-Order-Summary-by-Id](../../doc/controllers/orders.md#get-order-summary-by-id)
* [Orders-Transactions](../../doc/controllers/orders.md#orders-transactions)
* [Fulfill-Order](../../doc/controllers/orders.md#fulfill-order)
* [Confirm-Payments](../../doc/controllers/orders.md#confirm-payments)
* [Create-Fingerprint](../../doc/controllers/orders.md#create-fingerprint)
* [Create-Connected-Order](../../doc/controllers/orders.md#create-connected-order)
* [Refund-Order-Group](../../doc/controllers/orders.md#refund-order-group)


# Create-Order

Creates a new order.

```ruby
def create_order(idempotency_key: nil,
                 body: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `idempotency_key` | `UUID \| String` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`Order`](../../doc/models/order.md) | Body, Optional | Order request body. |

## Requires scope

### cpdIssuedJWT

`orders:write`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`OrderCore`](../../doc/models/order-core.md).

## Related Callbacks

| Name | Description |
|  --- | --- |
| [Completion](../../doc/events/callbacks/callbacks/completion.md) | Called upon completion of the Hosted Payment Page (HPP).<br><br>Will send a server-to-server response with the ultimate result and information about the payments that happened. |

## Example Usage

```ruby
body = Order.new(
  merchant_order_reference: 'XAXP3JW',
  price_summary: PriceSummary.new(
    line_items: [
      Bundle.new(
        type: 'BUNDLE',
        title: 'Vacation Package',
        sku: 'XAXP3JW',
        quantity: 1,
        unit_price: NonNegativeAmount.new(
          currency: 'USD',
          value: 141896
        ),
        total_price: NonNegativeAmount.new(
          currency: 'USD',
          value: 138900
        ),
        bundled_items: [
          BundledAirlineFare.new(
            type: 'AIRLINE_FARE',
            title: 'Adult Airline Fare',
            sku: 'airline adt fare',
            quantity: 1,
            unit_price: NonNegativeAmount.new(
              currency: 'USD',
              value: 60196
            ),
            total_price: NonNegativeAmount.new(
              currency: 'USD',
              value: 60196
            ),
            pnr: 'PNR1111',
            carrier_name: 'SouthWest Airlines',
            fare_basis_codes: [
              'WLN0P2H'
            ],
            itinerary_type: ItineraryType::ROUND_TRIP,
            passenger_ids: [
              '1'
            ],
            passenger_type_code: 'ADT'
          ),
          BundledLodgingReservation.new(
            type: 'LODGING_RESERVATION',
            title: 'Hotel Fare',
            sku: 'hotel fare',
            quantity: 1,
            unit_price: NonNegativeAmount.new(
              currency: 'USD',
              value: 36000
            ),
            total_price: NonNegativeAmount.new(
              currency: 'USD',
              value: 36000
            ),
            booking_reference: 'XAXP3JW'
          ),
          BundledAutoRental.new(
            type: 'AUTO_RENTAL',
            title: 'Auto Rental Fare',
            sku: 'auto rental fare',
            quantity: 1,
            unit_price: NonNegativeAmount.new(
              currency: 'USD',
              value: 45700
            ),
            total_price: NonNegativeAmount.new(
              currency: 'USD',
              value: 45700
            ),
            booking_reference: '28088325US6'
          )
        ]
      ),
      Activity.new(
        type: 'ACTIVITY',
        title: 'WonderWorks Orlando',
        sku: 'XE-U5B9QQMQGDQEHP',
        quantity: 1,
        unit_price: NonNegativeAmount.new(
          currency: 'USD',
          value: 6400
        ),
        total_price: NonNegativeAmount.new(
          currency: 'USD',
          value: 6400
        ),
        start_time: DateTimeHelper.from_rfc3339('2023-07-08T12:13:14+01:00'),
        location: Location.new(
          country: 'US',
          name: 'Orlando'
        ),
        supplier_name: 'WonderWorks'
      ),
      Activity.new(
        type: 'ACTIVITY',
        title: 'Sneakers Painting Class in Celebration Town',
        sku: 'XE-UHTFQQCDGDQEHF',
        quantity: 1,
        unit_price: NonNegativeAmount.new(
          currency: 'USD',
          value: 5400
        ),
        total_price: NonNegativeAmount.new(
          currency: 'USD',
          value: 5400
        ),
        start_time: DateTimeHelper.from_rfc3339('2023-07-08T12:13:14+01:00'),
        location: Location.new(
          country: 'US',
          name: 'Orlando'
        ),
        supplier_name: 'Sneakers Painting'
      ),
      Activity.new(
        type: 'ACTIVITY',
        title: 'Florida Everglades Airboat Tour and Wild Florida Admission with Optional Lunch',
        sku: 'XE-TDBUQQHMG4QQAH',
        quantity: 1,
        unit_price: NonNegativeAmount.new(
          currency: 'USD',
          value: 3675
        ),
        total_price: NonNegativeAmount.new(
          currency: 'USD',
          value: 3675
        ),
        start_time: DateTimeHelper.from_rfc3339('2023-07-08T12:13:14+01:00'),
        location: Location.new(
          country: 'US',
          name: 'Orlando'
        ),
        supplier_name: 'Airboat Inc'
      )
    ],
    total_price: NonNegativeAmount.new(
      currency: 'USD',
      value: 169375
    ),
    tax_lines: [
      Tax.new(
        title: 'Air Taxes and Fees',
        price: NonNegativeAmount.new(
          currency: 'USD',
          value: 10000
        )
      )
    ]
  ),
  sales_channel: SalesChannel::IBE,
  hpp_data: HppData.new(
    completion_redirect: CompletionRedirect.new(
      success_url: 'https://merchant-site.com/payments/success',
      cancel_url: 'https://merchant-site.com/payments/cancel',
      failure_url: 'https://merchant-site.com/payments/failure'
    ),
    taxes_and_fees_breakdown_page: TaxesAndFeesBreakdownPage.new(
      sections: [
        InformationalPriceSection.new(
          rows: [
            InformationalPriceRow.new(
              title: 'US Transportation Tax',
              amount: Amount.new(
                currency: 'USD',
                value: 1000
              ),
              amount_descriptor: 'x3 Passengers'
            ),
            InformationalPriceRow.new(
              title: 'US Security Service Fee',
              amount: Amount.new(
                currency: 'USD',
                value: 1000
              ),
              amount_descriptor: 'x1 Lap Child'
            )
          ],
          total_row: TotalRow.new(
            title: 'Total Taxes and Fees',
            amount: Amount.new(
              currency: 'USD',
              value: 4000
            )
          ),
          type: 'AIR'
        )
      ]
    ),
    breadcrumbs: [
      Breadcrumb.new(
        title: 'Hotel',
        status: Status::DONE
      ),
      Breadcrumb.new(
        title: 'Flights',
        status: Status::DONE
      ),
      Breadcrumb.new(
        title: 'Rental Car',
        status: Status::DONE
      ),
      Breadcrumb.new(
        title: 'Review',
        status: Status::DONE
      ),
      Breadcrumb.new(
        title: 'Travelers',
        status: Status::DONE
      ),
      Breadcrumb.new(
        title: 'Add Ons',
        status: Status::DONE
      ),
      Breadcrumb.new(
        title: 'Payment',
        status: Status::IN_PROGRESS
      ),
      Breadcrumb.new(
        title: 'Summary',
        status: Status::PENDING
      )
    ],
    page_type: PageType::FULL_PAGE_REDIRECT,
    callback_url: 'https://api.merchant-site.com/payments/cpd/callback'
  ),
  buyer: Buyer.new(
    is_guest: false,
    merchant_customer_id: 'A012345678',
    name: CompletePersonName.new(
      given_name: 'John',
      family_name: 'Smith'
    ),
    country: 'US'
  ),
  industry_data: IndustryData.new(
    airline_data: [
      AirlineIndustryData.new(
        pnr: 'PNR1111',
        itinerary_type: ItineraryType::ROUND_TRIP,
        passengers: [
          Passenger.new(
            given_name: 'DARRYL',
            family_name: 'PROSPER',
            id: '1',
            type: 'ADT',
            name_prefix: 'Mr.',
            date_of_birth: Date.iso8601('2000-01-01'),
            gender: Gender::MALE,
            email: 'JasimeHowell34241@gmail.com',
            phone: Phone.new(
              phone_number: '1234567890',
              phone_country_code: '+1'
            )
          )
        ],
        itinerary: [
          TravelJourney.new(
            journey_segment: JourneySegment::OUTBOUND,
            legs: [
              TravelLeg.new(
                id: 'OUT-01',
                origin: Airport.new(
                  country: 'US',
                  name: 'Dallas Love Field Airport',
                  iata_code: 'DAL'
                ),
                destination: Airport.new(
                  country: 'US',
                  name: 'Orlando International Airport',
                  iata_code: 'MCO'
                ),
                departure_time: DateTimeHelper.from_rfc3339('2023-07-08T06:35:00+01:00'),
                arrival_time: DateTimeHelper.from_rfc3339('2023-07-08T10:05:00+01:00'),
                booking_class_code: 'W',
                service_level: 'Economy',
                carrier: Carrier.new(
                  code: 'WN',
                  name: 'Southwest Airlines'
                ),
                flight_number: 'WN770',
                stop_over_allowed: false
              )
            ]
          )
        ]
      )
    ]
  )
)

result = orders_api.create_order(body: body)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Example Response *(as JSON)*

```json
{
  "id": "ord_s5raFzPCU3yqlVJiTcI7FN",
  "status": {
    "type": "ACTIVE"
  },
  "merchantOrderReference": "PNR01",
  "createdAt": "2019-08-24T14:15:22Z",
  "totalPrice": {
    "value": 138900,
    "currency": "USD"
  },
  "links": {
    "hppRedirect": "https://hpp.cellpointdigital.com/page/ord_s5raFzPCU3yqlVJiTcI7FN"
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 401 | Authorization Required | `APIException` |
| 403 | Forbidden | [`ProblemException`](../../doc/models/problem-exception.md) |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 500 | Internal Server Error | [`ProblemException`](../../doc/models/problem-exception.md) |
| 502 | Bad Gateway | `APIException` |
| 503 | Service Unavailable | `APIException` |


# Get-Order-by-Id

Retrieve a specific order

```ruby
def get_order_by_id(order_id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order_id` | `String` | Template, Required | Order to retrieve<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |

## Requires scope

### cpdIssuedJWT

`orders:read`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`Order`](../../doc/models/order.md).

## Example Usage

```ruby
order_id = 'ord_s5raFzPCU3yqlVJiTcI7FN'

result = orders_api.get_order_by_id(order_id)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Example Response *(as JSON)*

```json
{
  "merchantOrderReference": "XAXP3JW",
  "status": {
    "type": "ACTIVE"
  },
  "id": "ord_s5raFzPCU3yqlVJiTcI7FN",
  "createdAt": "2019-08-24T14:15:22Z",
  "totalPrice": {
    "value": 138900,
    "currency": "USD"
  },
  "links": {
    "hppRedirect": "https://hpp.cellpointdigital.com/page/ord_s5raFzPCU3yqlVJiTcI7FN"
  },
  "priceSummary": {
    "lineItems": [
      {
        "title": "Vacation Package",
        "type": "BUNDLE",
        "sku": "XAXP3JW",
        "quantity": 1,
        "unitPrice": {
          "currency": "USD",
          "value": 141896
        },
        "totalPrice": {
          "currency": "USD",
          "value": 138900
        },
        "bundledItems": [
          {
            "title": "Adult Airline Fare",
            "type": "AIRLINE_FARE",
            "sku": "airline adt fare",
            "quantity": 1,
            "unitPrice": {
              "currency": "USD",
              "value": 60196
            },
            "totalPrice": {
              "currency": "USD",
              "value": 60196
            },
            "pnr": "PNR1111",
            "carrierName": "SouthWest Airlines",
            "passengerIds": [
              "1"
            ],
            "fareBasisCodes": [
              "WLN0P2H",
              "WLN0P2H"
            ],
            "itineraryType": "ROUND_TRIP",
            "passengerTypeCode": "ADT"
          },
          {
            "title": "Hotel Fare",
            "type": "LODGING_RESERVATION",
            "sku": "hotel fare",
            "quantity": 1,
            "unitPrice": {
              "currency": "USD",
              "value": 36000
            },
            "totalPrice": {
              "currency": "USD",
              "value": 36000
            },
            "bookingReference": "XAXP3JW"
          },
          {
            "title": "Auto Rental Fare",
            "type": "AUTO_RENTAL",
            "sku": "auto rental fare",
            "quantity": 1,
            "unitPrice": {
              "currency": "USD",
              "value": 45700
            },
            "totalPrice": {
              "currency": "USD",
              "value": 45700
            },
            "bookingReference": "28088325US6"
          }
        ]
      },
      {
        "title": "WonderWorks Orlando",
        "type": "ACTIVITY",
        "sku": "XE-U5B9QQMQGDQEHP",
        "quantity": 1,
        "unitPrice": {
          "currency": "USD",
          "value": 6400
        },
        "totalPrice": {
          "currency": "USD",
          "value": 6400
        },
        "location": {
          "country": "US",
          "name": "Orlando"
        },
        "supplierName": "WonderWorks",
        "startTime": "2023-07-08T12:13:14+01:00"
      },
      {
        "title": "Sneakers Painting Class in Celebration Town",
        "type": "ACTIVITY",
        "sku": "XE-UHTFQQCDGDQEHF",
        "quantity": 1,
        "unitPrice": {
          "currency": "USD",
          "value": 5400
        },
        "totalPrice": {
          "currency": "USD",
          "value": 5400
        },
        "location": {
          "country": "US",
          "name": "Orlando"
        },
        "supplierName": "Sneakers Painting",
        "startTime": "2023-07-08T12:13:14+01:00"
      },
      {
        "title": "Florida Everglades Airboat Tour and Wild Florida Admission with Optional Lunch",
        "type": "ACTIVITY",
        "sku": "XE-TDBUQQHMG4QQAH",
        "quantity": 1,
        "unitPrice": {
          "currency": "USD",
          "value": 3675
        },
        "totalPrice": {
          "currency": "USD",
          "value": 5400
        },
        "location": {
          "country": "US",
          "name": "Orlando"
        },
        "supplierName": "Airboat Inc",
        "startTime": "2023-07-08T12:13:14+01:00"
      }
    ],
    "taxLines": [
      {
        "title": "Air Taxes and Fees",
        "price": {
          "currency": "USD",
          "value": 10000
        }
      },
      {
        "title": "Other taxes",
        "price": {
          "currency": "USD",
          "value": 5000
        }
      }
    ],
    "totalPrice": {
      "currency": "USD",
      "value": 170400
    }
  },
  "industryData": {
    "airlineData": [
      {
        "pnr": "PNR1111",
        "itineraryType": "ROUND_TRIP",
        "passengers": [
          {
            "givenName": "DARRYL",
            "familyName": "PROSPER",
            "namePrefix": "Mr.",
            "dateOfBirth": "2000-01-01",
            "gender": "MALE",
            "email": "JasimeHowell34241@gmail.com",
            "phone": {
              "phoneNumber": "1234567890",
              "phoneCountryCode": "+1"
            },
            "id": "1",
            "type": "ADT"
          }
        ],
        "itinerary": [
          {
            "journeySegment": "OUTBOUND",
            "legs": [
              {
                "id": "OUT-01",
                "origin": {
                  "country": "US",
                  "name": "Dallas Love Field Airport",
                  "iataCode": "DAL"
                },
                "destination": {
                  "country": "US",
                  "name": "Orlando International Airport",
                  "iataCode": "MCO"
                },
                "departureTime": "2023-07-08T06:35:00+01:00",
                "arrivalTime": "2023-07-08T10:05:00+01:00",
                "bookingClassCode": "W",
                "serviceLevel": "Economy",
                "carrier": {
                  "code": "WN",
                  "name": "Southwest Airlines"
                },
                "flightNumber": "WN770",
                "stopOverAllowed": false
              }
            ]
          },
          {
            "journeySegment": "INBOUND",
            "legs": [
              {
                "id": "IN-01",
                "origin": {
                  "country": "US",
                  "name": "Orlando International Airport",
                  "iataCode": "MCO"
                },
                "destination": {
                  "country": "US",
                  "name": "Dallas Love Field Airport",
                  "iataCode": "DAL"
                },
                "departureTime": "2023-07-10T06:25:00+01:00",
                "arrivalTime": "2023-07-10T08:00:00+01:00",
                "bookingClassCode": "W",
                "serviceLevel": "Economy",
                "carrier": {
                  "code": "WN",
                  "name": "Southwest Airlines"
                },
                "flightNumber": "WN2915",
                "stopOverAllowed": false
              }
            ]
          }
        ]
      }
    ],
    "lodgingData": [
      {
        "bookingReference": "XAXP3JW",
        "groupName": "Marriot Hotels",
        "groupCode": "Marriott",
        "brandName": "Renaissance",
        "brandCode": "BR",
        "checkInDate": "2024-11-15",
        "checkOutDate": "2024-11-16",
        "numberOfGuests": 1,
        "guests": [
          {
            "givenName": "Darryl",
            "familyName": "Prosper"
          }
        ],
        "property": {
          "name": "Renaissance Orlando at SeaWorld",
          "code": "FNA33T6B",
          "address": {
            "streetAddress1": "6677 Sea Harbor Dr",
            "officeBoxNumber": "",
            "locality": "Orlando",
            "region": "FL",
            "postalCode": "32821",
            "country": "US"
          },
          "email": "JasimeHowell34241@gmail.com",
          "phone": {
            "phoneNumber": "1234567890",
            "phoneCountryCode": "+1"
          }
        },
        "customerServicePhone": {
          "phoneNumber": "1234567890",
          "phoneCountryCode": "+1"
        },
        "fireSafetyIndicator": true,
        "rooms": [
          {
            "id": "00001",
            "roomType": "STD",
            "bedType": "KING (type 3 ?)",
            "description": "Standard King Room"
          }
        ]
      }
    ],
    "autoRentalData": [
      {
        "bookingReference": "28088325US6",
        "vehicle": {
          "description": "Group Z - Chevrolet Tahoe or similar",
          "vehicleType": "SUV (type 3)",
          "manufacturer": "Ford",
          "model": "Explorer",
          "numDoors": 5,
          "passengerCapacity": 5,
          "airconditioned": true
        },
        "isSimilarModelAllowed": true,
        "unlimitedMiles": true,
        "drivers": [
          {
            "givenName": "Darryl",
            "familyName": "Prosper"
          }
        ],
        "companyName": "Avis",
        "pickupTime": "2023-07-08T13:00:00Z",
        "returnTime": "2023-07-10T13:00:00Z",
        "pickupLocation": {
          "location": "Avis MCO",
          "isAirport": true,
          "airportIataCode": "MCO",
          "streetAddress1": "1 Jeff Fuqua Blvd",
          "locality": "Orlando",
          "region": "FL",
          "postalCode": "32827",
          "country": "US"
        },
        "returnLocation": {
          "location": "Avis MCO",
          "isAirport": true,
          "airportIataCode": "MCO",
          "streetAddress1": "1 Jeff Fuqua Blvd",
          "locality": "Orlando",
          "region": "FL",
          "postalCode": "32827",
          "country": "US"
        }
      }
    ]
  },
  "rewards": [
    {
      "amountEarned": 1325,
      "rewardProgram": "RAPID REWARDS",
      "rewardName": "RAPID REWARDS",
      "description": "Earn 1325 Rapid Reward points!"
    }
  ],
  "salesChannel": "IBE",
  "hppData": {
    "pageType": "FULL_PAGE_REDIRECT",
    "completionRedirect": {
      "successUrl": "https://merchant-site.com/payments/success",
      "cancelUrl": "https://merchant-site.com/payments/cancel",
      "failureUrl": "https://merchant-site.com/payments/failure"
    },
    "callbackUrl": "https://api.merchant-site.com/payments/cpd/callback",
    "taxesAndFeesBreakdownPage": {
      "sections": [
        {
          "type": "AIR",
          "rows": [
            {
              "title": "US Transportation Tax",
              "amount": {
                "currency": "USD",
                "value": 1000
              },
              "amountDescriptor": "x3 Passengers"
            },
            {
              "title": "US Security Service Fee",
              "amount": {
                "currency": "USD",
                "value": 1000
              },
              "amountDescriptor": "x1 Lap Child"
            }
          ],
          "totalRow": {
            "title": "Total Taxes and Fees",
            "amount": {
              "currency": "USD",
              "value": 4000
            }
          }
        }
      ]
    },
    "breadcrumbs": [
      {
        "title": "Hotel",
        "status": "DONE"
      },
      {
        "title": "Flights",
        "status": "DONE"
      },
      {
        "title": "Rental Car",
        "status": "DONE"
      },
      {
        "title": "Review",
        "status": "DONE"
      },
      {
        "title": "Travelers",
        "status": "DONE"
      },
      {
        "title": "Add Ons",
        "status": "DONE"
      },
      {
        "title": "Payment",
        "status": "IN_PROGRESS"
      },
      {
        "title": "Summary",
        "status": "PENDING"
      }
    ]
  }
}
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


# Get-Order-Summary-by-Id

Retrieve the status and summary of a specific order.

Same information can be retrieved from the callback of [Create Order](#tag/Orders/operation/create-order).
This can be polled as an alternative to that callback.

The information from the endpoint will change when the `order.status` has changed. Changes to transactions within an order will not cause a
new version of this resource to be available.

As such, do not use the endpoint to get real-time information about an active order that a buyer is attempting to pay for.
The status will only change once the order is fully paid and has transitioned to the `PAID` state.

For polling, we recommend using the `If-None-Match` header and sending the ETag, so a `304` will be responded with if the resource has not changed.

```ruby
def get_order_summary_by_id(order_id,
                            if_none_match: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order_id` | `String` | Template, Required | Order to retrieve status of.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `if_none_match` | `Date` | Header, Optional | The `If-None-Match` HTTP request header makes the request conditional.<br>For `GET` and `HEAD` methods, the server will return the requested resource,<br>with a `200` status, only if it doesn't have an `ETag` matching the given ones.<br>For other methods, the request will be processed only if the eventually existing resource's `ETag` doesn't match any of the values listed.<br><br>When the condition fails for `GET` and `HEAD` methods,<br>then the server must return HTTP status code `304` (Not Modified).<br>For methods that apply server-side changes, the status code `412` (Precondition Failed) is used.<br>Note that the server generating a `304` response MUST generate any of the following header fields<br>that would have been sent in a `200` (OK) response to the same request: Cache-Control, Content-Location, Date, ETag, Expires, and Vary.<br><br>The comparison with the stored `ETag` uses the weak comparison algorithm,<br>meaning two files are considered identical if the content is equivalent<br>— they don't have to be identical byte by byte. For example,<br>two pages that differ by their creation date in the footer would still be considered identical.<br><br>When used in combination with `If-Modified-Since`, `If-None-Match` has precedence (if the server supports it).<br><br>There are two common use cases:<br><br>- For `GET` and `HEAD` methods, to update a cached entity that has an associated ETag.<br>- For other methods, and in particular for `PUT`,<br>  `If-None-Match` used with the * value can be used to save a file not known to exist,<br>  guaranteeing that another upload didn't happen before, losing the data of the previous put;<br>  this problem is a variation of the lost update problem. |

## Requires scope

### cpdIssuedJWT

`buyer`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`OrderPaymentSummary`](../../doc/models/order-payment-summary.md).

## Example Usage

```ruby
order_id = 'ord_s5raFzPCU3yqlVJiTcI7FN'

result = orders_api.get_order_summary_by_id(order_id)

if result.success?
  puts result.data
elsif result.error?
  warn result.errors
end
```

## Example Response *(as JSON)*

```json
{
  "order": {
    "id": "ord_s5raFzPCU3yqlVJiTcI7FN",
    "status": {
      "type": "ACTIVE"
    },
    "merchantOrderReference": "PNR01",
    "createdAt": "2019-08-24T14:15:22Z",
    "totalPrice": {
      "value": 138900,
      "currency": "USD"
    },
    "links": {
      "hppRedirect": "https://hpp.cellpointdigital.com/page/ord_s5raFzPCU3yqlVJiTcI7FN"
    }
  },
  "transactions": []
}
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


# Orders-Transactions

Retrieve all transactions connected to an order.

A transaction includes:

- Payments
- Refunds
- Payouts

```ruby
def orders_transactions(order_id)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order_id` | `String` | Template, Required | Order to retrieve all transactions for.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |

## Requires scope

### cpdIssuedJWT

`orders:read`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`OrderTransactions`](../../doc/models/order-transactions.md).

## Example Usage

```ruby
order_id = 'ord_s5raFzPCU3yqlVJiTcI7FN'

result = orders_api.orders_transactions(order_id)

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


# Fulfill-Order

Fulfills a completed order.

```ruby
def fulfill_order(order_id,
                  idempotency_key: nil,
                  body: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order_id` | `String` | Template, Required | Order to fulfill.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `idempotency_key` | `UUID \| String` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`FulfilledOrder`](../../doc/models/fulfilled-order.md) | Body, Optional | Order fulfillment request body. |

## Requires scope

### cpdIssuedJWT

`orders:write`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`OrderPaymentSummary`](../../doc/models/order-payment-summary.md).

## Example Usage

```ruby
order_id = 'ord_s5raFzPCU3yqlVJiTcI7FN'

body = FulfilledOrder.new(
  fulfillment_status: FulfillmentStatus::FULFILLED,
  fulfilled_order_amount: NonNegativeAmount.new(
    currency: 'USD',
    value: 169375
  ),
  unfulfilled_order_amount: NonNegativeAmount.new(
    currency: 'USD',
    value: 0
  ),
  tax_lines: [
    FulfilledTaxLine.new(
      title: 'Air Taxes and Fees',
      price: NonNegativeAmount.new(
        currency: 'USD',
        value: 10000
      ),
      fulfillment_status: FulfillmentStatus::FULFILLED
    ),
    FulfilledTaxLine.new(
      title: 'Other taxes',
      price: NonNegativeAmount.new(
        currency: 'USD',
        value: 5000
      ),
      fulfillment_status: FulfillmentStatus::FULFILLED
    )
  ],
  line_items: [
    FulfilledBundle.new(
      type: 'BUNDLE',
      fulfillment_status: FulfillmentStatus::FULFILLED,
      title: 'Vacation Package',
      sku: 'XAXP3JW',
      quantity: 1,
      unit_price: NonNegativeAmount.new(
        currency: 'USD',
        value: 138900
      ),
      total_price: NonNegativeAmount.new(
        currency: 'USD',
        value: 138900
      )
    ),
    FulfilledActivity.new(
      type: 'ACTIVITY',
      fulfillment_status: FulfillmentStatus::FULFILLED,
      title: 'WonderWorks Orlando',
      sku: 'XE-U5B9QQMQGDQEHP',
      quantity: 1,
      unit_price: NonNegativeAmount.new(
        currency: 'USD',
        value: 6400
      ),
      total_price: NonNegativeAmount.new(
        currency: 'USD',
        value: 6400
      )
    ),
    FulfilledActivity.new(
      type: 'ACTIVITY',
      fulfillment_status: FulfillmentStatus::FULFILLED,
      title: 'Sneakers Painting Class in Celebration Town',
      sku: 'XE-UHTFQQCDGDQEHF',
      quantity: 1,
      unit_price: NonNegativeAmount.new(
        currency: 'USD',
        value: 5400
      ),
      total_price: NonNegativeAmount.new(
        currency: 'USD',
        value: 5400
      )
    ),
    FulfilledActivity.new(
      type: 'ACTIVITY',
      fulfillment_status: FulfillmentStatus::FULFILLED,
      title: 'Florida Everglades Airboat Tour and Wild Florida Admission with Optional Lunch',
      sku: 'XE-TDBUQQHMG4QQAH',
      quantity: 1,
      unit_price: NonNegativeAmount.new(
        currency: 'USD',
        value: 3675
      ),
      total_price: NonNegativeAmount.new(
        currency: 'USD',
        value: 3675
      )
    )
  ]
)

result = orders_api.fulfill_order(
  order_id,
  body: body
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
| 403 | Forbidden | [`ProblemException`](../../doc/models/problem-exception.md) |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 500 | Internal Server Error | [`ProblemException`](../../doc/models/problem-exception.md) |
| 502 | Bad Gateway | `APIException` |
| 503 | Service Unavailable | `APIException` |


# Confirm-Payments

Before the payment can transition to a PAID state, the terms and conditions must be accepted.
Each payment can mark itself as accepting those terms, but if the payments weren't marked so,
an additional call to this endpoint would be required after all the payments have been made.

```ruby
def confirm_payments(order_id,
                     idempotency_key: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order_id` | `String` | Template, Required | Order to accept Terms and Conditions for<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `idempotency_key` | `UUID \| String` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |

## Requires scope

### cpdIssuedJWT

`buyer`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ruby
order_id = 'ord_s5raFzPCU3yqlVJiTcI7FN'

idempotency_key = '37ca9c97-d1d1-4c62-89e8-706891a563ed'

result = orders_api.confirm_payments(
  order_id,
  idempotency_key: idempotency_key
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


# Create-Fingerprint

Creates a new fingerprint for a buyer.

```ruby
def create_fingerprint(order_id,
                       idempotency_key: nil,
                       body: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order_id` | `String` | Template, Required | OrderId to save the fingerprint against.<br><br>**Constraints**: *Minimum Length*: `26`, *Maximum Length*: `26`, *Pattern*: `^ord_[a-zA-Z0-9]{22}$` |
| `idempotency_key` | `UUID \| String` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`BuyerFingerprint`](../../doc/models/buyer-fingerprint.md) | Body, Optional | Buyer Fingerprint to be saved. |

## Requires scope

### cpdIssuedJWT

`buyer`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ruby
order_id = 'ord_s5raFzPCU3yqlVJiTcI7FN'

idempotency_key = '37ca9c97-d1d1-4c62-89e8-706891a563ed'

body = BuyerFingerprint.new(
  device_os: DeviceOs::IOS,
  fingerprints: [
    Fingerprint.new(
      service: 'Accertify',
      fingerprint: '1234567890'
    )
  ]
)

result = orders_api.create_fingerprint(
  order_id,
  idempotency_key: idempotency_key,
  body: body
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
| 403 | Forbidden | [`ProblemException`](../../doc/models/problem-exception.md) |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 500 | Internal Server Error | [`ProblemException`](../../doc/models/problem-exception.md) |
| 502 | Bad Gateway | `APIException` |
| 503 | Service Unavailable | `APIException` |


# Create-Connected-Order

Creates an order connected to other orders within an existing Order Group.

An Order Group is made by passing an `orderGroupId` when [creating an order](#tag/Orders/operation/create-order).

```ruby
def create_connected_order(order_group_id,
                           idempotency_key: nil,
                           body: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order_group_id` | `String` | Template, Required | Order group in which to make the connected order.<br><br>**Constraints**: *Minimum Length*: `10`, *Maximum Length*: `50` |
| `idempotency_key` | `UUID \| String` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`Order`](../../doc/models/order.md) | Body, Optional | Order request body. |

## Requires scope

### cpdIssuedJWT

`orders:write`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`OrderCore`](../../doc/models/order-core.md).

## Related Callbacks

| Name | Description |
|  --- | --- |
| [Completion](../../doc/events/callbacks/callbacks/completion.md) | Called upon completion of the Hosted Payment Page (HPP).<br><br>Will send a server-to-server response with the ultimate result and information about the payments that happened. |

## Example Usage

```ruby
order_group_id = '20241102SPNR123'

body = Order.new(
  merchant_order_reference: 'XAXP3JW',
  price_summary: PriceSummary.new(
    line_items: [
      Bundle.new(
        type: 'BUNDLE',
        title: 'Vacation Package',
        sku: 'XAXP3JW',
        quantity: 1,
        unit_price: NonNegativeAmount.new(
          currency: 'USD',
          value: 141896
        ),
        total_price: NonNegativeAmount.new(
          currency: 'USD',
          value: 138900
        ),
        bundled_items: [
          BundledAirlineFare.new(
            type: 'AIRLINE_FARE',
            title: 'Adult Airline Fare',
            sku: 'airline adt fare',
            quantity: 1,
            unit_price: NonNegativeAmount.new(
              currency: 'USD',
              value: 60196
            ),
            total_price: NonNegativeAmount.new(
              currency: 'USD',
              value: 60196
            ),
            pnr: 'PNR1111',
            carrier_name: 'SouthWest Airlines',
            fare_basis_codes: [
              'WLN0P2H'
            ],
            itinerary_type: ItineraryType::ROUND_TRIP,
            passenger_ids: [
              '1'
            ],
            passenger_type_code: 'ADT'
          ),
          BundledLodgingReservation.new(
            type: 'LODGING_RESERVATION',
            title: 'Hotel Fare',
            sku: 'hotel fare',
            quantity: 1,
            unit_price: NonNegativeAmount.new(
              currency: 'USD',
              value: 36000
            ),
            total_price: NonNegativeAmount.new(
              currency: 'USD',
              value: 36000
            ),
            booking_reference: 'XAXP3JW'
          ),
          BundledAutoRental.new(
            type: 'AUTO_RENTAL',
            title: 'Auto Rental Fare',
            sku: 'auto rental fare',
            quantity: 1,
            unit_price: NonNegativeAmount.new(
              currency: 'USD',
              value: 45700
            ),
            total_price: NonNegativeAmount.new(
              currency: 'USD',
              value: 45700
            ),
            booking_reference: '28088325US6'
          )
        ]
      ),
      Activity.new(
        type: 'ACTIVITY',
        title: 'WonderWorks Orlando',
        sku: 'XE-U5B9QQMQGDQEHP',
        quantity: 1,
        unit_price: NonNegativeAmount.new(
          currency: 'USD',
          value: 6400
        ),
        total_price: NonNegativeAmount.new(
          currency: 'USD',
          value: 6400
        ),
        start_time: DateTimeHelper.from_rfc3339('2023-07-08T12:13:14+01:00'),
        location: Location.new(
          country: 'US',
          name: 'Orlando'
        ),
        supplier_name: 'WonderWorks'
      ),
      Activity.new(
        type: 'ACTIVITY',
        title: 'Sneakers Painting Class in Celebration Town',
        sku: 'XE-UHTFQQCDGDQEHF',
        quantity: 1,
        unit_price: NonNegativeAmount.new(
          currency: 'USD',
          value: 5400
        ),
        total_price: NonNegativeAmount.new(
          currency: 'USD',
          value: 5400
        ),
        start_time: DateTimeHelper.from_rfc3339('2023-07-08T12:13:14+01:00'),
        location: Location.new(
          country: 'US',
          name: 'Orlando'
        ),
        supplier_name: 'Sneakers Painting'
      ),
      Activity.new(
        type: 'ACTIVITY',
        title: 'Florida Everglades Airboat Tour and Wild Florida Admission with Optional Lunch',
        sku: 'XE-TDBUQQHMG4QQAH',
        quantity: 1,
        unit_price: NonNegativeAmount.new(
          currency: 'USD',
          value: 3675
        ),
        total_price: NonNegativeAmount.new(
          currency: 'USD',
          value: 3675
        ),
        start_time: DateTimeHelper.from_rfc3339('2023-07-08T12:13:14+01:00'),
        location: Location.new(
          country: 'US',
          name: 'Orlando'
        ),
        supplier_name: 'Airboat Inc'
      )
    ],
    total_price: NonNegativeAmount.new(
      currency: 'USD',
      value: 169375
    ),
    tax_lines: [
      Tax.new(
        title: 'Air Taxes and Fees',
        price: NonNegativeAmount.new(
          currency: 'USD',
          value: 10000
        )
      )
    ]
  ),
  sales_channel: SalesChannel::IBE,
  hpp_data: HppData.new(
    completion_redirect: CompletionRedirect.new(
      success_url: 'https://merchant-site.com/payments/success',
      cancel_url: 'https://merchant-site.com/payments/cancel',
      failure_url: 'https://merchant-site.com/payments/failure'
    ),
    taxes_and_fees_breakdown_page: TaxesAndFeesBreakdownPage.new(
      sections: [
        InformationalPriceSection.new(
          rows: [
            InformationalPriceRow.new(
              title: 'US Transportation Tax',
              amount: Amount.new(
                currency: 'USD',
                value: 1000
              ),
              amount_descriptor: 'x3 Passengers'
            ),
            InformationalPriceRow.new(
              title: 'US Security Service Fee',
              amount: Amount.new(
                currency: 'USD',
                value: 1000
              ),
              amount_descriptor: 'x1 Lap Child'
            )
          ],
          total_row: TotalRow.new(
            title: 'Total Taxes and Fees',
            amount: Amount.new(
              currency: 'USD',
              value: 4000
            )
          ),
          type: 'AIR'
        )
      ]
    ),
    breadcrumbs: [
      Breadcrumb.new(
        title: 'Hotel',
        status: Status::DONE
      ),
      Breadcrumb.new(
        title: 'Flights',
        status: Status::DONE
      ),
      Breadcrumb.new(
        title: 'Rental Car',
        status: Status::DONE
      ),
      Breadcrumb.new(
        title: 'Review',
        status: Status::DONE
      ),
      Breadcrumb.new(
        title: 'Travelers',
        status: Status::DONE
      ),
      Breadcrumb.new(
        title: 'Add Ons',
        status: Status::DONE
      ),
      Breadcrumb.new(
        title: 'Payment',
        status: Status::IN_PROGRESS
      ),
      Breadcrumb.new(
        title: 'Summary',
        status: Status::PENDING
      )
    ],
    page_type: PageType::FULL_PAGE_REDIRECT,
    callback_url: 'https://api.merchant-site.com/payments/cpd/callback'
  ),
  buyer: Buyer.new(
    is_guest: false,
    merchant_customer_id: 'A012345678',
    name: CompletePersonName.new(
      given_name: 'John',
      family_name: 'Smith'
    ),
    country: 'US'
  ),
  industry_data: IndustryData.new(
    airline_data: [
      AirlineIndustryData.new(
        pnr: 'PNR1111',
        itinerary_type: ItineraryType::ROUND_TRIP,
        passengers: [
          Passenger.new(
            given_name: 'DARRYL',
            family_name: 'PROSPER',
            id: '1',
            type: 'ADT',
            name_prefix: 'Mr.',
            date_of_birth: Date.iso8601('2000-01-01'),
            gender: Gender::MALE,
            email: 'JasimeHowell34241@gmail.com',
            phone: Phone.new(
              phone_number: '1234567890',
              phone_country_code: '+1'
            )
          )
        ],
        itinerary: [
          TravelJourney.new(
            journey_segment: JourneySegment::OUTBOUND,
            legs: [
              TravelLeg.new(
                id: 'OUT-01',
                origin: Airport.new(
                  country: 'US',
                  name: 'Dallas Love Field Airport',
                  iata_code: 'DAL'
                ),
                destination: Airport.new(
                  country: 'US',
                  name: 'Orlando International Airport',
                  iata_code: 'MCO'
                ),
                departure_time: DateTimeHelper.from_rfc3339('2023-07-08T06:35:00+01:00'),
                arrival_time: DateTimeHelper.from_rfc3339('2023-07-08T10:05:00+01:00'),
                booking_class_code: 'W',
                service_level: 'Economy',
                carrier: Carrier.new(
                  code: 'WN',
                  name: 'Southwest Airlines'
                ),
                flight_number: 'WN770',
                stop_over_allowed: false
              )
            ]
          )
        ]
      )
    ]
  )
)

result = orders_api.create_connected_order(
  order_group_id,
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
  "id": "ord_s5raFzPCU3yqlVJiTcI7FN",
  "status": {
    "type": "ACTIVE"
  },
  "merchantOrderReference": "PNR01",
  "createdAt": "2019-08-24T14:15:22Z",
  "totalPrice": {
    "value": 138900,
    "currency": "USD"
  },
  "links": {
    "hppRedirect": "https://hpp.cellpointdigital.com/page/ord_s5raFzPCU3yqlVJiTcI7FN"
  }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 401 | Authorization Required | `APIException` |
| 403 | Forbidden | [`ProblemException`](../../doc/models/problem-exception.md) |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 500 | Internal Server Error | [`ProblemException`](../../doc/models/problem-exception.md) |
| 502 | Bad Gateway | `APIException` |
| 503 | Service Unavailable | `APIException` |


# Refund-Order-Group

Refunds an entire order group.

An Order Group is made by passing an `orderGroupId` when [creating an order](#tag/Orders/operation/create-order).

```ruby
def refund_order_group(order_group_id,
                       idempotency_key: nil,
                       body: nil)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `order_group_id` | `String` | Template, Required | Order to fulfill.<br><br>**Constraints**: *Minimum Length*: `10`, *Maximum Length*: `50` |
| `idempotency_key` | `UUID \| String` | Header, Optional | A unique identifier.<br><br>If you don't receive a response (for example, in case of a timeout), you can safely retry the request with the same header.<br>If the system already processed the request, the response to the first attempt will be returned without duplication.<br><br>Idempotency-Keys will last for 24hrs. After this time, please do a GET call to the resource to check the status.<br><br>> This is used only in `POST` requests, so they have the same idempotency guarantees as `PUT`. |
| `body` | [`RefundRequest`](../../doc/models/refund-request.md) | Body, Optional | Refund request body. |

## Requires scope

### cpdIssuedJWT

`orders:write`

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `data` property of this instance returns the response data which is of type [`RefundOrderGroupPost201Response`](../../doc/models/refund-order-group-post-201-response.md).

## Example Usage

```ruby
order_group_id = '20241102SPNR123'

body = RefundRequest.new(
  refund_type: RefundType::PARTIAL,
  amount: NonNegativeAmount.new(
    currency: 'USD',
    value: 10000
  ),
  reason: RefundReason.new(
    code: 'XY',
    description: 'Service unfulfilled.'
  ),
  channel: 'IBE',
  custom: {
    'customProperty1' => { 'detail' => 'Custom Value' },
    'customProperty2' => { 'detail' => 'Other Value' }
  }
)

result = orders_api.refund_order_group(
  order_group_id,
  body: body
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
| 403 | Forbidden | [`ProblemException`](../../doc/models/problem-exception.md) |
| 406 | Cannot generate content acceptable according to the `Accept` headers in the request | [`ProblemException`](../../doc/models/problem-exception.md) |
| 500 | Internal Server Error | [`ProblemException`](../../doc/models/problem-exception.md) |
| 502 | Bad Gateway | `APIException` |
| 503 | Service Unavailable | `APIException` |

