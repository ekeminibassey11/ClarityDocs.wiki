# Overview
This documentation will help you know how to create a payout using Circle's API.

## Authentication
All requests require an auth token for authentication. Get your auth token from [Sandbox](https://app-sandbox.circle.com/).

**Authorization**: Bearer `<token>` where `<token>` is your auth key.

## Endpoint - Create a Payout

HTTP Request - POST

URL - v1/businessAccount/payouts

## Parameters

Sample Request

<img width="673" height="305" alt="Sample request" src="https://github.com/user-attachments/assets/fffc18f8-5a09-4c80-9ad5-89f62f1dd496" />

Sample Response

<img width="684" height="301" alt="Sample response" src="https://github.com/user-attachments/assets/3d4160b3-b763-4234-9898-f8213a10acb7" />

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

## Response

201 - Successfully created a payout

## Possible Errors

| Code | Meaning | Likely Cause |
--- | --- | --- | 
| 400 | Bad request | Syntax error |
| 401 | Malformed authorization | Incorrect API key |


_Note: This is a self-directed documentation sample created for portfolio purposes, based on Circle API._

