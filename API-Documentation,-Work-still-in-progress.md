# Retrieve restaurants for a postal code

Retrieves the names and IDs of restaurants in the specified postal code.

## URL

`GET https://api.example.com/restaurant`

## Query Parameters

| Parameter | Description | Type | Required | Notes |
--- | --- | --- | --- | --- 
| **postalCode** | Postal code for restaurants | string | Required | |
| **type** | The type of restaurant | string | Optional | Default is all types. See Note |
| **offset** | The index to start with | integer | Optional |
| **limit** | The number of results to return | integer | Optional |

> _Note: To get a list of restaurant types, make a restaurant type request_

## Header

| Header Name | Description | Required | Values |
--- | --- | --- | ---
| **Bearer** | The access token | Required | See Authorisation section |
| **Accept** | The format of the data to be returned | Optional | application/json, application/xml. Default is application/json |

## Sample Request

`GET https://api.example.com/restaurant?postalCode=98115&type=indian`

Bearer: 234c234892e08f

Accept: application/json

## Response

| Element | Description | Type | Notes |
--- | --- | --- | ---
| **Bearer** | The access token | Required | See Authorisation section |
| **Accept** | The format of the data to be returned | Optional | application/json, application/xml. Default is application/json

## Sample Response

{

   "postalCode": "98115",

   "type": "indian",

   "restaurants": [

    {

      name: