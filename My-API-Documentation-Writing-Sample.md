# Sample Strip API Documentation
## Introduction
**What is Stripe?**

Stripe is a financial services company that assists businesses in accepting online and in-person payments. Stripe software runs in the background as your point-of-sale (POS) system accepts payments. Stripe is the safe infrastructure that smoothly withdraws money from customers' accounts and deposits the money in the business's accounts, and vice-versa for product returns.

**What is this API about?**

This API helps developers and engineers navigate through Stripe's testing platform when setting up an account.

**How to use this API documentation**

Use this API for financial services of online store

## How to Connect to the Stripe API
... to connect to the Stripe API, you need to use the https://api.stripe.com base URL.
You also need to register for an account on stripe.com, to get full access...

## How to Authenticate to the Stripe API
 -> go there, do the thing, obtain API key
Stripe API support the following types of authentication:
- bearer token
 -for example: "Authorization: Bearer sk_test_51QuFVnDN3unLLX2UeM1xZHrHoS0Xyi2O72ZsZ7B51cvaJBn9smrtL0INrUnKo6bMfqcOEOV9FJouloO5vF0XnKG800xlP6hVk2"

## Requests and Responses of the Stripe API

What are the requests you can use?
What can you expect as a response?

## Functionality
What can one do using the Strip API?

As a developer, using the Stripe API you can:
- check balance on a credit card
- ...
### Balance
You can use the balance request to learn what amount is available on a credit card.

`GET` operation is possible only for this request!

End-point for this operation:

`{{baseUrl}}/v1/balance`
#### Responses
Responses will return under codes.

Code `200: OK`

`{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "usd",
            "source_types": {
                "card": 0
            }
        }
    ]
}`


#### Parameters:
Parameter 1 - this is when you should use it; optional/mandatory, type, prefixed values, etc.
