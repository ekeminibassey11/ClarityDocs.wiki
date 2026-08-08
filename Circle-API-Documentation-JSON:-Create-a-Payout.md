# Overview
This documentation will help you know how to create a payout using Circle's API.

## Authentication
All requests require an auth token for authentication. Get your auth token from [Sandbox](https://app-sandbox.circle.com/).

**Authorization**: Bearer `<token>` where `<token>` is your auth key.

## Endpoint - Create a Payout

HTTP Request - `POST`

URL - `https://api-sandbox.circle.com/v1/businessAccount/payouts`
## Example

Sample Request

`curl --request POST \
  --url https://api-sandbox.circle.com/v1/businessAccount/payouts \
  --header 'Authorization: Bearer <your-sandbox-api-key>' \
  --header 'Content-Type: application/json' \
  --data '
{
  "idempotencyKey": "ba943ff1-ca16-49b2-ba55-1057e70ca5c7",
  "destination": {
    "id": "b8627ae8-732b-4d25-b947-1df8f4007a29"
  },
  "amount": {
    "amount": "3.14"
  }
}
'`

Sample Response

<img width="684" height="301" alt="Sample response" src="https://github.com/user-attachments/assets/3d4160b3-b763-4234-9898-f8213a10acb7" />

## Parameters

| Name | Type | Required | Description | Tested |
--- | --- | --- | --- | --- | 
| idempotency key | String | Yes | It is a universally unique identifier (UUID) | Yes |
| sourceWalletId | String | Yes | Universally unique identifier of the sender's wallet | No |
| destination | Object | Yes | This is the destination account | Yes |
| destination.**type**  | String  | Yes | Type of payout. Example wire, cubix, sepa | Yes |
| destination.**id** | String | Yes | Unique system generated identifier for the entity | Yes |
| destination.**name** | String | Yes | Name of bank account | No |
| amount | Object | Yes | Amount being paid out| Yes |
| amount.**amount** | Number | Yes | Amount of money | Yes |
| amount.**currency** | String | Yes | Currency used | Yes |
|toAmount | Object | No | Used when requesting currency exchange | No |
|toAmount.**amount** | Number | No | Amount of money | No |
| toAmount.**currency** | String | No | Currency used | No | 


_Note: `destination.id` must reference a bank account or wallet already registered with your Circle sandbox account (created via a separate destinations endpoint). Using a placeholder or unregistered ID will result in a `400 Bad Request`._
## Response Fields

| Name | Type | Required | Description |
--- | --- | --- | --- | 
| fees | Object | Yes | Fees charged for the transaction |
| fees.**amount** | String | Yes | Amount of money charged |
| fees.**currency** | String | Yes | Currency used | 


## Response

201 - Successfully created a payout

## Possible Errors

| Code | Meaning | Likely Cause |
--- | --- | --- | 
| 400 | Bad request | Syntax error |
| 401 | Malformed authorization | Incorrect destination ID |
| 1112 | Fiat account not found | `destination.id` doesn't match a registered bank account in the sandbox |


_Note: This is a self-directed documentation sample created for portfolio purposes, based on Circle API._

