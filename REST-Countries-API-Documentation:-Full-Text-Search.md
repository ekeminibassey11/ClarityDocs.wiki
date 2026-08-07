# Overview

REST Countries is a public API that returns structured data about the world's countries, including names, currencies, languages, geography, and population. This document will help developers to conduct a full text search about any country of choice.

## Authorization

All requests require an API key. To get an API key, create an account with [REST Countries](https://restcountries.com/).

**Authorization**: Bearer `<your-api-key>`

**HTTP Request**: `GET`

**URL**: `https://api.restcountries.com/countries/v5?q={query}`

## Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| q | string | Yes | Search term to partially match against a country's name, capital, or code |
| limit | integer | No | This controls the number of responses. 1-100 on the free plan or up to 500 on the paid plan |
| pretty | boolean | No | when set to `1` or `true`, formats the response with line breaks and indentation for readability. Omit for compact output. |

## Response Fields

| Name | Type | Description |
 --- | --- | --- | 
| names.alternates | String | These are other names the country can be called. |
| names.common | String | This is the country's everyday name. |
| codes.alpha_2/alpha_3 | String | ISO country codes, two- and three-letter versions. Example: `CA` for Canada. |
| capitals | Array | This contains the country's capital(s). |
| flag.colours | Object | This is a description of the colours on the country's flag. |  
| flag.description | String | This is a description of the country's flag. | 
| region | String | This is the continent where the country is located. Example: Asia. | 
| subregion | String | This is the subcontinent where the country is located. Example: Southern Asia. | 
| currencies | Array | This shows the currency code, name, and symbol used by the country. |

_Note: The full response includes 80+ fields covering flags, borders, timezones, political leaders, and more. This table covers the fields most integrations use; the rest are available on request via the API's own reference._

## Example 

**Request**

`const response = await fetch(
    'https://api.restcountries.com/countries/v5?q=stan&limit=5&pretty=1',
    { headers: { 'Authorization': 'Bearer <your-api-key>' } }
);
const data = await response.json();`

**Response**

<img width="672" height="412" alt="Response" src="https://github.com/user-attachments/assets/5281b0f1-3f92-46ed-9df7-1119a6467fef" />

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


