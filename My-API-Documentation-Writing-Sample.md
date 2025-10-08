This is the technical writing portfolio of Deeksha Negi.

# Sample Stripe API Documentation
## Introduction
 -> What is Stripe; What's this API all about; Use this API for ... finance management of online stores...
## How to Connect to the Stripe API
... To connect to the Stripe API, you need to use the https://api.stripe.com
You also need to register for an account on stripe.com to be able to get full access...

## How to Authenticate to the Stripe API?
go there...do that ... obtain the API Key.
Stripe API support the following types of authentication:
- bearer token ...
give an example how it may look like:
Authorization: Bearer sk_test_51SFV6VRsCdpvk75QHJQVOnXEoWAvY1qy848rO4Z6TugoFfJGD084Ia0e5yrGtc9BJhd2eVYGlMIs1SisRwRKdznm001slonKBU"

## Requests and Responses of the Stripe API
What are the requests you can use...
What can you expect as a response...

## Functionality
What can one do using Stripe API?
As a developer using the Stripe API:
- Check balance on a credit card
- ... 
### Balance
You can use the balance requests to find out what's the amount available on a credit card...

`GET` operation is possible only for this request!
End-point for this operation:
`{{baseUrl}}/v1/balance`

Responses will return standard codes

Response Code `200: OK`

`{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "aud",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "aud",
            "source_types": {
                "card": 0
            }
        }
    ],
    "refund_and_dispute_prefunding": {
        "available": [
            {
                "amount": 0,
                "currency": "aud"
            }
        ],
        "pending": [
            {
                "amount": 0,
                "currency": "aud"
            }
        ]
    }
}`
