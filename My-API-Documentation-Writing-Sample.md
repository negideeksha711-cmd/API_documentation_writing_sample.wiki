This is the technical writing portfolio of Deeksha Negi.

# Stripe API Documentation

## Table of Contents:
1. [Introduction](#introduction)
2. [Connecting to the Stripe API](#how-to-connect-to-the-stripe-api)
3. [Authentication](#how-to-authenticate-to-the-stripe-api)
4. [Requests and Responses](#requests-and-responses-of-the-stripe-api)
5. [Functionality](#functionality)
6. [Balance Operations](#balance)
- [Endpoint](#endpoint)
- [Parameters](#parameters)
- [Responses](#responses)
7. [Try it Yourself !](try-it-yourself-)

## Introduction
**What is Stripe?**  
Stripe is a powerful online payment processing platform that allows developers and businesses to manage transactions, accept payments, and handle financial operations through a secure API.


**What's this API all about?**  
The Stripe API is organized around [REST](http://en.wikipedia.org/wiki/Representational_State_Transfer). It uses resource-oriented URLs, accepts [form-encoded](https://en.wikipedia.org/wiki/POST_(HTTP)#Use_for_submitting_web_forms) request bodies, returns [JSON-encoded](http://www.json.org/) responses, and uses standard HTTP response codes, authentication, and verbs.

You can use the Stripe API in test mode, which doesn’t affect your live data or banking operations. The API key you use to [authenticate](https://docs.stripe.com/api/authentication) the request determines whether the request is live mode or test mode.

Use this API to check available and pending balances in your Stripe account — useful for tracking funds from online store transactions or service payments.


## How to Connect to the Stripe API  
To connect to the Stripe API, use this base URL:  
`https://api.stripe.com`  
You must create an account on [stripe.com](https://stripe.com/) to access your API keys which give you access to the Stripe dashboard and test environment.

## How to Authenticate to the Stripe API?
The Stripe API uses [API keys](https://docs.stripe.com/keys) to authenticate requests. 
You can view and manage your API keys in the [Stripe Dashboard](https://dashboard.stripe.com/login?redirect=/apikeys).
- Test mode secret keys have the prefix `sk_test_`
- Live mode secret keys have the prefix `sk_live_`  

Alternatively, you can use [restricted API keys](https://docs.stripe.com/keys#limit-access) for granular permissions.

Your API keys carry many privileges, so be sure to keep them secure!  Do not share your secret API keys in publicly accessible areas such as GitHub, client-side code, and so forth.

All API requests must be made over [HTTPS](http://en.wikipedia.org/wiki/HTTP_Secure). Calls made over plain HTTP will fail. API requests without authentication will also fail.  

The Stripe API uses Bearer Token Authentication.  
`Authorization: Bearer` `sk_test_51SF...`

All API requests must include your secret API key in the request header.  

## Requests and Responses of the Stripe API

**Requests**  
The Stripe API supports standard HTTP methods:

`GET` — Retrieve data

`POST` — Create new records

`DELETE` — Remove existing records

**Responses**  

The Stripe API returns JSON objects and uses conventional HTTP response codes to indicate the success or failure of an API request. 
In general: Codes in the _2xx_ range indicate success. Codes in the _4xx_ range indicate an error that failed given the information provided.

Code | Meaning | Description
-- | -- | --
200 | OK | Request succeeded
201 | Created | Resource created successfully
400 | Bad Request | Invalid Parameters
401 | Unauthorized | Invalid API key
404 | Not Found | Resource does not exist

## Functionality

As a developer using the Stripe API, you can:
- Check balance on a credit card
- Manage customers
- Handle payments and refunds
- Generate invoices
- Retrieve transaction history

## Balance  
You can use the balance requests to find out what's the amount available on a credit card.  
Only `GET` operation is possible for this request!  

### Endpoints

Endpoint for this operation:
`GET` `{{baseUrl}}/v1/balance`


### Parameters

None - The _`/v1/balance`_ endpoint does not accept any query or body parameters. Adding any parameters will result in a 400 Bad Request.


### Responses 

#### Success Response Example 

Response Code: `200 OK`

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


####Error Response Example

Response Code: `400 Bad Request`  
If any [parameters](#parameters) is added to the request, Stripe returns a 400 Bad Request error.

Invalid Example:

`GET {{baseUrl}}/v1/balance?parameter1=test`

Response:
`{
    "error": {
        "code": "parameter_unknown",
        "doc_url": "https://stripe.com/docs/error-codes/parameter-unknown",
        "message": "Received unknown parameter: parameter1",
        "param": "parameter1",
        "request_log_url": "https://dashboard.stripe.com/test/logs/req_tGVbGN9XvRtHxj?t=1759913139",
        "type": "invalid_request_error"`

## Try It Yourself !

Using cURL:

`curl https://api.stripe.com/v1/balance \
  -u sk_test_YOUR_SECRET_KEY_HERE:`

Note: Replace `sk_test_YOUR_SECRET_KEY_HERE` with your own Stripe test secret key.




