# Open Charge Map API Testing

## Overview

This project contains API tests for the Open Charge Map API v3, created using Postman.

The purpose is to verify the API's basic functionality, response structure, input handling, authentication, and response performance.

## API Under Test

**Base URL:** `https://api.openchargemap.io/v3`

The following endpoints are covered:

- `GET /poi/` – Retrieves charging point information based on location and search parameters.
- `GET /referencedata/` – Retrieves reference data, including charger types and connection types.

## Project Structure

- `Open_Charge_Map_API_Collection.json` – Exported Postman collection containing the requests and test scripts.
- `Open_Charge_Map_Environment_Template.json` – Environment template containing the variables required to execute the collection.
- `README.md` – Project documentation.
- `API_Test_Report.md` – Summary of test execution results and observations.

## Prerequisites

- Postman (Desktop or Web).
- An Open Charge Map API key.

An API key can be obtained through the Open Charge Map website:

https://map.openchargemap.io/#/search

## Environment Configuration

1. Open Postman.
2. Import `Open_Charge_Map_API_Collection.json`.
3. Import `Open_Charge_Map_Environment_Template.json`.
4. Open the imported environment.
5. Replace `YOUR_API_KEY` with your own Open Charge Map API key.
6. Save the environment.
7. Select the imported environment before running the collection.

The environment uses the following variables:

| Variable | Description | Default value |
|---|---|---|
| `base_url` | API base URL | `https://api.openchargemap.io/v3` |
| `api_key` | Open Charge Map API key | `YOUR_API_KEY` |
| `latitude` | Search latitude | `52.5200` |
| `longitude` | Search longitude | `13.4050` |
| `distance` | Search radius | `10` |
| `countrycode` | Country ISO code | `DE` |
| `maxresults` | Maximum number of results | `10` |

## Test Coverage

### 1. Retrieve POIs

Tests the successful retrieval of charging point information.

Validations include:

- HTTP status code is 200.
- Response time is below 1000 ms.
- Response is valid JSON.
- Response body is an array.
- Charging point records contain the expected fields and data types.
- Returned charging points belong to the requested country.
- Number of results does not exceed the configured maximum.

### 2. Retrieve Reference Data

Tests the successful retrieval of reference data.

Validations include:

- HTTP status code is 200.
- Response time is below 1000 ms.
- Response is valid JSON.
- Expected reference data collections are present.
- Charger type records contain the expected fields and data types.
- Connection type records contain the expected fields and data types.
- IDs are unique within each collection.

### 3. Authentication Tests

Two negative scenarios are included:

- Request without an API key – expected HTTP 403.
- Request with an invalid API key – expected HTTP 403.

Both scenarios also verify that the response contains the appropriate error message and is not successful.

### 4. Input Validation Exploratory Requests

Additional requests were created to explore invalid coordinate inputs:

- Non-numeric latitude (`abc`).
- Invalid latitude (`999`).
- Invalid longitude (`999`).

The API returned HTTP 200 for these requests. These observations are documented for further investigation; they are not treated as confirmed defects because the expected behavior for invalid coordinates was not specified.

## Running the Tests

1. Open the imported collection in Postman.
2. Make sure the correct environment is selected.
3. Open the Collection Runner.
4. Select the `Open Charge Map API Tests` collection.
5. Select only the following two requests for the performance execution:
   - `Retrieve POIs`
   - `Retrieve Reference Data`
6. Choose **Validate request correctness and test results**.
7. Set the iteration count to 5.
8. Click **Run** to execute the selected requests.

The performance execution covered the two main positive requests, with five iterations each.

The authentication and exploratory input-validation requests can also be executed individually to verify their respective scenarios.

The collection contains automated assertions in the individual request scripts. The Collection Runner displays the test results after execution.

## Performance Observations

A collection run with five iterations was performed.

- First run: 69 passed, 1 failed. One response exceeded the 1000 ms threshold, taking 3597 ms.
- Second run: 70 passed, 0 failed.
- Average response time in the first run: 887 ms.
- Average response time in the second run: 680 ms.

The initial response-time failure was not consistently reproduced in the second run. It may have been caused by temporary network or server response variation; the exact cause was not established.

## Notes

- The API key is intentionally excluded from the exported environment template.
- Users must provide their own API key before running the collection.
- Response-time assertions use a threshold of 1000 ms, as specified in the assignment.
- Invalid coordinate behavior requires clarification against the API's expected input-validation rules.