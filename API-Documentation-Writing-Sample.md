Technical writing portfolio of Art Camacho

# Sample Stripe API Documentation
 
## Introduction

Stripe is an Irish-American multinational payment service provider that lets merchants accept credit and debit cards among other forms of payment. 

The  Stripe API is used for finance management online stores.

## How to connect to the Stripe API

To connect to the Stripe API, use the https://api.stripe.com base URL.
Register for an account on Stripe.com to be able to get full access.

## How to authenticate to the Stripe API
Stripe API supports the following types of authentication:
- bearer token
Give an example how it may look like:
"Authorization: Bearer sk_test_51OkXbfFJqhUGOiERR9p9Qn79rwfw0evU3rvTSCpejQTD6hcxsCq3c1QPaHtziZIxAXj0fUd0keH4MPEjgUy8llw100DcjOb6Ib"

## Requests and Responses of the Stripe API

What is the request you can use.

What can you expect as a response
200: Ok

400 : bad request

## Functionality 
What can you do using the Stripe API?

As a developer using the Stripe API you can use to:
- Check balance on a credit card
### Balance 
Use the balance request to find out what the is the amount available on a credit card.
`GET` operation is possible only for this request
End-point for this operation:
`{{baseUrl}}/v1/balance`

Responses return standard codes

Response code `200: OK`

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
            "currency": "usd"
            "source_types": {
               "card": 0
            }
        }
    ]
}`

#### Parameters:

`Parameter1` - This is when you should use it. Type: optional/mandatory. 







