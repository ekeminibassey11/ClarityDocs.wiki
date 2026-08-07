# Overview

REST Countries is a public API that returns structured data about the world's countries, including names, currencies, languages, geography, and population. This document will help developers to conduct a full text search about any country of choice.

## Authorization

All requests require an API key. To get an API key, create an account with [REST Countries](https://restcountries.com/).

**Authorization**: Bearer `<your-api-key>`

**HTTP Request**: `GET`

**URL**: `https://api.restcountries.com/countries/v5?q={query}`

## Response Fields

| Name | Type | Required | Description |
 --- | --- | --- | --- | 
| names.alternates | String | Yes | These are other names the country can be called. |
| names.common | String | Yes | This is the country's everyday name. |
| codes.alpha_2/alpha_3 | String | Yes | ISO country codes, two- and three-letter versions. Example: `CA` for Canada. |
| capitals | Array | Yes | This contains the country's capital(s). |
| flag.colours | Object | Yes | This is a description of the colours on the country's flag. |  
| flag.description | String | Yes | This is a description of the country's flag. | 
| region | String | Yes | This is the continent where the country is located. Example: Asia. | 
| subregion | String | Yes | This is the subcontinent where the country is located. Example: Southern Asia. | 
| currencies | Array | Yes | This shows the currency code, name and symbol used by the country. |

_Note: The full response includes 80+ fields covering flags, borders, timezones, political leaders, and more. This table covers the fields most integrations use; the rest are available on request via the API's own reference._

## Example 

**Request**

<img width="677" height="190" alt="Request" src="https://github.com/user-attachments/assets/663e85a9-5028-4057-ba07-6eb44fbb4b5c" />

**Response**

<img width="672" height="412" alt="Response" src="https://github.com/user-attachments/assets/2db22f94-8c32-4fda-953e-2c64685dca5d" />

## Error Codes

Errors encountered usually include the message describing the failure.

| Status | Meaning | 
 --- | --- | 
| 200 | Successful |
| 400 | Malformed request caused by empty query |
| 401 | Missing, unauthorized, revoked, or expired API key |
| 403 | Forbidden request. When limit is more than 100 on unpaid plans |
| 405 | HTTP method not allowed. The only allowed method is `GET` |


_This is a self-directed documentation sample created for portfolio purposes, based on the public REST Countries API._ 


