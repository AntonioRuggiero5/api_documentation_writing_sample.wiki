# Sample Strip API Documentation
## Introduction
**What is Stripe?**

Stripe is a financial services company that assists businesses in accepting online and in-person payments. Stripe software runs in the background as your point-of-sale (POS) system accepts payments. Stripe is the safe infrastructure that smoothly withdraws money from customers' accounts and deposits the money in the business's accounts, and vice-versa for product returns.

**What is this API about?**

This API helps developers and engineers navigate Stripe's testing platform when setting up an account and addressing processing errors.

**How to use this API documentation**

Use this API to help set up a new Stripe account and resolve processing errors.

## How to Connect to the Stripe API
1. Connect to the Stripe API with the https://api.stripe.com base URL.

2. Register for an account on stripe.com for full access.

3. Locate the navigation bar to the left. 'Click' on "developers" at the bottom and select API reference.

<img width="231" alt="Screenshot 2025-02-28 at 10 49 20" src="https://github.com/user-attachments/assets/430386a2-8fcf-4c8e-a899-fe16b591155f" />

<img width="228" alt="Screenshot 2025-02-28 at 10 50 56" src="https://github.com/user-attachments/assets/f2cd581f-8672-4945-a4a5-5e4e3bba5c40" />

4. This reference guide will assist you when you test in Postman.

## Download Stripe API in Postman

Stripe has made their API documentation available in testing grounds that you can use in Postman. In Postman and Github, you can test different commands and controls while modifying your website and business's payment methods.

1. Download Postman and create account.

2. Search for 'stripedev' in the search bar and select 'stripe developer APIs'.

![Screenshot 2025-02-28 at 11 31 54](https://github.com/user-attachments/assets/2bd15ea4-6cce-4148-986a-ca58880c466a)

3. Postman will open a page with multiple APIs. You can either select the most recent one, or select "Stripe Developers" to access all APIs. Select your preference.

4. You should now be looking at your Postman workspace with the navigation bar on the left (options: collections, environments, monitors, history). Select collections.

5. All APIs will be locked. You need to unlock the API by forking it (making a copy of all resources).

6. Select your API, and click on the three dots. Select 'create a fork'.

![Screenshot 2025-02-28 at 11 47 00](https://github.com/user-attachments/assets/e4933299-0f44-45cf-8079-a71a456fb59c)

7. Label the fork so that it stands out from other collections. This fork should copy to your Workspace. Select 'fork collection' when ready to copy.

![Screenshot 2025-02-28 at 11 48 29](https://github.com/user-attachments/assets/e15c450d-2ada-44f6-bd7a-7ee2f3ef51ad)

8. Stripe API will autopopulate in your collections in the editable version.

## How to Authenticate to the Stripe API
Stripe needs to know the identity of each user, so you need an API key that is unique to you.

Follow these steps to obtain your API key:
1. Go to your Strip test dashboard.

`https://dashboard.stripe.com/test/dashboard`

2. Select the 'developers' button at the bottom of the navigation bar and click on 'API keys'.

<img width="219" alt="Screenshot 2025-02-28 at 12 16 33" src="https://github.com/user-attachments/assets/6d155ab1-85b9-4a57-9494-a41206de71c0" />

3. You should see a publishable key and secret key. Click on the secret key to copy it to the clipboard.

4. Go to Postman and open the Stripe API.

5. In the main window, you'll find a smaller navigation bar with overview, authorization, scripts, variables, and runs. Select 'Authorization'.

6. Make sure your **Auth Type** is 'Bearer Token'. Paste your secret key in the token box.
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
