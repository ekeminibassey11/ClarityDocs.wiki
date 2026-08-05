# Overview

REST Countries is a public API that returns structured data about the world's countries, including names, currencies, languages, geography, and population. This document will help developers to conduct a full text search about any country of choice.

## Authorization

All requests require an API key. To get an API key, create an account with [REST Countries](https://restcountries.com/).

**Authorization**: Bearer `<your-api-key>`

**HTTP Request**: `GET`

**URL**: `/countries/v5?q={query}`

## Parameters

| Name | Type | Required | Description |
 --- | --- | --- | --- | 
| names.alternates | String |
| names.common | String |
| codes.alpha_2/alpha_3 | String |