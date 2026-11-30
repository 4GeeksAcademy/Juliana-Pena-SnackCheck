# SnackCheck — Test Log

## Overview

This document records the tests performed on the SnackCheck n8n workflow using Hoppscotch.

## Test Results

| ID | Test case | Expected result | Observed result | Status |
|---|---|---|---|---|
| T01 | Empty barcode | HTTP 400 — empty request | Empty request error returned | PASS |
| T02 | Invalid barcode | HTTP 400 — invalid barcode | Invalid barcode error returned | PASS |
| T03 | Product not found | HTTP 404 — product not found | Product not found response returned | PASS |
| T04 | Missing nutritional information | HTTP 200 — insufficient data, no verdict | Insufficient data response returned | PASS |
| T05 | Nutella | Unhealthy; concern score 2 | Unhealthy; concern score 2 | PASS |
| T06 | Tosh Mix Nuts and Seeds | Moderate; concern score 1 | Moderate; concern score 1 | PASS |
| T07 | Coca-Cola | Unhealthy due to Nutri-Score E; concern score 0 | Unhealthy; concern score 0 | PASS |

## Detailed Observations

### T01 — Empty barcode
The workflow detects a request without a barcode and returns an HTTP 400 response.

### T02 — Invalid barcode
The workflow detects an invalid barcode format and returns an HTTP 400 response.

### T03 — Product not found
The Open Food Facts lookup does not find the requested product. The workflow returns HTTP 404.

### T04 — Insufficient nutritional data
When required nutritional fields are missing or empty, the workflow does not classify the product. It returns an insufficient-data response with HTTP 200.

### T05 — Nutella
- Product: Nutella
- Barcode: 3017620422003
- Nutri-Score: E
- Concern score: 2
- Final verdict: Unhealthy

### T06 — Tosh Mix Nuts and Seeds
- Nutri-Score: B
- Concern score: 1
- Final verdict: Moderate

### T07 — Coca-Cola
- Nutri-Score: E
- Sugar: 10.3 g/100 g
- Concern score: 0
- Traffic-light verdict: Healthy
- Final verdict: Unhealthy

This test confirms that the worse of the traffic-light verdict and Nutri-Score verdict determines the final classification.

## Testing Tool

Hoppscotch was used to send POST requests to the production webhook and inspect the JSON responses.

## Conclusion

The recorded tests confirm the main workflow paths: request validation, product lookup, nutritional data validation, deterministic classification, concern score calculation, AI-generated analysis, and API responses.
