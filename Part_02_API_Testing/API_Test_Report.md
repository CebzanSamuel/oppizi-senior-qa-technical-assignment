# Open Charge Map API – Test Report

## 1. Test Overview

**Application:** Open Charge Map API v3  
**Testing tool:** Postman  
**Testing type:** API functional, negative, response structure and performance testing  
**Base URL:** `https://api.openchargemap.io/v3`

### Objectives

- Verify successful retrieval of charging point information.
- Verify successful retrieval of reference data.
- Validate response status codes and response structure.
- Verify API authentication handling.
- Explore API behavior with invalid coordinate inputs.
- Verify that response times meet the specified threshold of 1000 ms.

## 2. Test Execution Summary

| Test area | Assertions | Result |
|---|---:|---|
| Retrieve POIs | 7 | Passed |
| Retrieve Reference Data | 7 | Passed |
| Missing API Key | 3 | Passed |
| Invalid API Key | 3 | Passed |
| **Total** | **20** | **All passed** |

The 20 assertions represent the distinct assertions configured across the four automated requests. The Collection Runner performance executions covered the two main positive requests, with five iterations each, resulting in 70 assertion executions per run.

The three exploratory coordinate requests were executed separately and are discussed below.

## 3. Detailed Results

### 3.1 Retrieve POIs

**Endpoint:** `GET /poi/`

**Result:** Passed (7/7 assertions)

Verified:
- HTTP 200 response.
- Response time below 1000 ms.
- Valid JSON response.
- Response body is an array.
- Charging point records contain the expected fields and data types.
- Returned locations belong to the requested country.
- Number of results does not exceed the configured maximum.

### 3.2 Retrieve Reference Data

**Endpoint:** `GET /referencedata/`

**Result:** Passed (7/7 assertions)

Verified:
- HTTP 200 response.
- Response time below 1000 ms.
- Valid JSON response.
- Expected reference data collections are present.
- Charger type records contain the expected fields and data types.
- Connection type records contain the expected fields and data types.
- IDs are unique within each collection.

### 3.3 Authentication – Missing API Key

**Endpoint:** `GET /poi/`

**Result:** Passed (3/3 assertions)

**Actual response:**
- HTTP 403 Forbidden.
- Error message: `You must specify an API key using the key query parameter or x-api-key header.`

The API correctly rejected the request without an API key.

### 3.4 Authentication – Invalid API Key

**Endpoint:** `GET /poi/`

**Result:** Passed (3/3 assertions)

**Actual response:**
- HTTP 403 Forbidden.
- Error message: `Invalid API key.`

The API correctly rejected the request with an invalid API key.

## 4. Exploratory Input Validation

The following requests were executed using an otherwise valid API key and the same search parameters, with one coordinate changed at a time.

| Scenario | Input | Actual status |
|---|---|---|
| Non-numeric latitude | `latitude=abc` | 200 OK |
| Invalid latitude | `latitude=999` | 200 OK |
| Invalid longitude | `longitude=999` | 200 OK |

The API returned HTTP 200 for all three requests.

**Observation:** The API appears to accept these coordinate inputs without returning an HTTP error.

**Further investigation:** The expected behavior for invalid or out-of-range coordinates should be confirmed against the API specification. These results are recorded as observations rather than confirmed defects.

## 5. Performance Results

A Collection Runner execution with five iterations was performed, covering the two main positive requests.

| Execution | Passed | Failed | Average response time |
|---|---:|---:|---:|
| First run | 69 | 1 | 887 ms |
| Second run | 70 | 0 | 680 ms |

During the first execution, one response took 3597 ms and exceeded the 1000 ms threshold.

The second execution passed all assertions. The initial response-time failure was not reproduced.

**Conclusion:** The response-time requirement was met in the second execution, although the first run indicates that response times can vary. Further repeated monitoring would be useful to assess consistency.

## 6. Conclusion

The tested Open Charge Map API endpoints returned the expected successful responses and response structures under the configured test conditions.

Authentication checks confirmed that requests without an API key or with an invalid API key are rejected.

The second collection execution passed all 70 assertions, including the response-time checks. One response-time outlier occurred during the first execution.

Invalid coordinate inputs returned HTTP 200 and have been documented for further investigation, as their expected handling was not defined in the assignment.

Overall, the tested functionality performed as expected based on the available requirements and test conditions.