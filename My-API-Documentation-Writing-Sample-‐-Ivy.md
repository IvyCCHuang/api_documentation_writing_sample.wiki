This is the technical writing portfolio of Ivy CC Huang.

# Sample Stripe API Documentation
## Introduction
-> What is Stripe? What is this API all about? Use this API for... financial management of online stores...
## How to Connect to the Stripe API?
... To connect to the Stripe API, use the https://api.stripe.com base URL. 
You also need to register for an account on Stripe.com to get full access...

## How to authenticate to the Stripe API
Go there... to the... obtain the API key. 
Stripe API supports the following types of authentication: 
- bearer token
...
Give an example of how it may look like: 
Authorization: Bearer sk_test_51ODP0pERvan9WDVFVk3T6NCJcMcTETt3reK6tG1fpMSi4Z1BMRZwTLJqGErdAmOu1J4aBLy6EKRgQAyN7BtEQoRn00nFZPP5mE

## Requests and Responses of the Stripe API

What are the requests you can use? 
What can you expect in a response?
200 OK
400 Bad Request

## Functionality
What can you do using the Stripe API?

As a developer using the Stripe API, you can: 
- Check the balance on a credit card
- ...

# Balance
You can use the balance request to find out what the amount is available on a credit card...

GET operation is possible only for this request. 
END point for this operation:
>`{{baseUrl}}/v1/balance`

#### Responses
Response will return standard codes.

Code 200: OK
{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "hkd",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "hkd",
            "source_types": {
                "card": 0
            }
        }
    ]
}

#### Parameters

`parameter 1`: this is when you should use it: type; optional/mandatory; do we have prefixed value? enter an example...

