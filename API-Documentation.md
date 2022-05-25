# Retrieve restaurants for a postal code

Retrieves the names and IDs of restaurants in the specified postal code.

## URL

`GET https://apipheny.io/support`

## Query Parameters

| Parameter | Description | Type | Required | Notes |
--- | --- | --- | --- | --- 
| **postalCode** | Postal code for restaurants | string | Required | |
| **type** | The type of restaurant | string | Optional | Default is all types. See Note |
| **offset** | The index to start with | integer | Optional |
| **limit** | The number of results to return | integer | Optional |


