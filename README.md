# Juliana-Pena-SnackCheck
# SnackCheck — Nutrition Verification

SnackCheck is an automated nutritional assessment workflow built with **n8n**, **Open Food Facts**, and **Groq AI**.

The project receives a product barcode, retrieves nutritional information, evaluates the product using deterministic nutritional rules, and generates a clear explanation with the help of an AI model.

## Project Overview

SnackCheck helps users understand the nutritional profile of packaged food products through a simple API request.

**Main features:**
- Barcode validation.
- Product lookup using Open Food Facts.
- Nutritional data extraction.
- Deterministic nutritional classification.
- Concern score calculation.
- AI-generated nutritional explanation and recommendations.
- Standard handling of invalid requests, missing products, and insufficient nutritional data.

## Technologies

- **n8n:** Workflow automation.
- **Open Food Facts API:** Product and nutritional information.
- **Groq API:** AI-generated explanations.
- **Hoppscotch:** API testing.
- **Excalidraw:** Workflow architecture diagram.

## Workflow Architecture

1. **Webhook:** Receives a POST request containing a product barcode.
2. **Input validation:** Checks whether the barcode is present and valid.
3. **Open Food Facts API:** Retrieves product information.
4. **Product validation:** Checks whether the product exists.
5. **Edit Fields:** Extracts product and nutritional fields.
6. **Nutrition validation:** Checks that the required nutritional information is available.
7. **Nutrition Classification:** Applies the traffic-light nutritional rules.
8. **Calculate Concern Score:** Counts the number of nutrients classified as high and determines the final verdict.
9. **Groq AI:** Generates a nutritional summary, positive and negative aspects, recommendations, and allergen information.
10. **Respond to Webhook:** Returns the final analysis to the API caller.

An additional Merge node is configured in Append mode for the audit branch.

## Nutritional Classification Rules

All nutritional values are evaluated per 100 g.

### Traffic-light rules

| Nutrient | Classification |
|---|---|
| Sugar | Low: less than 5 g |
| Sugar | Moderate: 5–22.5 g |
| Sugar | High: more than 22.5 g |
| Fat | High: more than 17.5 g |
| Salt | High: more than 1.5 g |

### Traffic-light verdict

- 0 high nutrients: Healthy
- 1 high nutrient: Moderate
- 2 or 3 high nutrients: Unhealthy

### Nutri-Score verdict

- A or B: Healthy
- C: Moderate
- D or E: Unhealthy

If Nutri-Score is unknown or missing, SnackCheck uses only the traffic-light verdict.

The final verdict is always the worse result of the traffic-light classification and Nutri-Score classification.

### Concern Score

The concern score is the number of nutrients classified as high, expressed as an integer from 0 to 3.

It is an independent indicator and does not determine the final verdict by itself.

## API Usage

**Production endpoint:**

`https://jp16243.app.n8n.cloud/webhook/nutrition-check-v2`

**Method:** POST

**Request body:**

```json
{
  "barcode": "3017620422003"
}
```

The barcode above corresponds to Nutella and can be used as an example request.

## Test Cases

The workflow was tested using Hoppscotch.

| Test | Expected behavior | Observed result |
|---|---|---|
| Empty barcode | HTTP 400 | Passed |
| Invalid barcode | HTTP 400 | Passed |
| Product not found | HTTP 404 | Passed |
| Missing nutritional data | Insufficient data response, HTTP 200 | Passed |
| Nutella | Unhealthy, concern score 2 | Passed |
| Tosh Mix Nuts and Seeds | Moderate, concern score 1 | Passed |
| Coca-Cola | Unhealthy due to Nutri-Score E, concern score 0 | Passed |

## Project Files

- `snackcheck-workflow.json`: Exported n8n workflow.
- `Snackcheck_workflow.excalidraw`: Workflow architecture diagram.
- `README.md`: Project documentation.
- `test-log.md`: Test execution record.
- `CHANGELOG.md`: Project change history.

## Security Notes

The Open Food Facts API does not require an API key for product lookup.

Groq credentials are configured in n8n and should not be shared publicly or committed to the repository.

## Project Objective

The objective of SnackCheck is to combine deterministic nutritional rules with AI-generated explanations to provide understandable and consistent nutritional assessments for packaged food products.
