# Overview
This documentation will help you know how to create a payout using Circle's API.

## Authentication
All requests require an auth token for authentication. Get your auth token from [Sandbox](https://app-sandbox.circle.com/).

**Authorization**: Bearer `<token>` where `<token>` is your auth key.

## Endpoint - Create a Payout

HTTP Request - POST

URL - v1/businessAccount/payouts

### Parameters

<img width="665" height="646" alt="JSON Document" src="https://github.com/user-attachments/assets/e042f4ca-db1d-457a-80a7-fd54a987ce97" />

| Name | Type | Required | Description |
--- | --- | --- | --- | 
| idempotency key | String | Yes | It is a universally unique identifier (UUID) |
| sourceWalletId | Number | Yes | Universally unique identifier of the sender's wallet |
| destination | Object | Yes | This is the destination account |
| destination.**type**  | String  | Yes | Type of payout. Example wire, cubix, sepa |  
| destination.**id** | String | Yes | Unique system generated identifier for the entity |
| destination.**name** | String | Yes | Name of bank account |
| amount | Object | Yes | |
| amount.**amount** | Number | Yes | Amount of money |
| amount.**currency** | String | Yes | Currency used |
|toAmount | Object | Yes | Used when requesting currency exchange |
|toAmount.**amount** | Number | Yes | Amount of money |
| toAmount.**currency** | String | Yes | Currency used | 
| fees | Object | Yes | Fees charged for the transaction |
| fees.**amount** | String | Yes | Amount of money charged |
| fees.**currency** | String | Yes | Currency used | 

## Possible Errors

| Code | Meaning | Likely Cause |
--- | --- | --- | 
| 201 | Insufficient funds | Not enough funds in the sender's wallet |
| 400 | Bad request | Syntax error |
| 401 | Malformed authorization | Incorrect API key |

