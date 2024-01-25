This is a technical writing portfolio

# What is the Stripe API, what is the purpose, what this API is all about, functionality

## How to Connect to this API, you need to use the Base URL https://api.stripe.com
-- You also need to Register for an account on Stripe.com

### How to Authenticate to Stripe API
- Obtain API key
Stripe supports the following types of authentication
-they do Bearer Authentication 
Authentication Bearer --- sk_test_51OcMG7ADXR4ODR91GnNlLwUGH6lsiFPclWUwoqnMgXd5NbBX9guADzVkV9f2FhgItmOR5NGp6dfXqOnnAuEtB5i200uDQRoHwk

### #  Request and Responses
What requets you can send what response you can expect

#####  What you can do with this particular API
Check the balance on the Credit Card

--You can only perform a `GET` operation on this EndPoint
--the EndPoint is 
`{{BaseURL}} `GET`  /v1/balance`

###  Responses
Response will return Standard code
Code `200: OK`
{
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
}

#### Parameters
-P`arrameter1`,  this is when you should use it;Type (Integer,String);optional


