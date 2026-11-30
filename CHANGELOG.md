# SnackCheck — Changelog

All notable changes to the SnackCheck project are documented in this file.

## [1.0.0] — Initial Release

### Added
- Created the SnackCheck workflow in n8n.
- Added a POST Webhook to receive product barcodes.
- Integrated the Open Food Facts API to retrieve product information.
- Added barcode validation and product existence checks.
- Added nutritional data extraction using Edit Fields.
- Added validation for missing nutritional information.
- Implemented deterministic traffic-light nutritional classification.
- Added Nutri-Score evaluation (A–E).
- Implemented the final verdict using the worse of the two classifications.
- Added a concern score based on the number of high nutrients (0–3).
- Integrated Groq AI to generate product summaries, positive and negative aspects, recommendations, and allergen information.
- Added standardized API responses for successful and unsuccessful requests.
- Added a Merge node configured in Append mode for the audit branch.
- Created the workflow architecture diagram in Excalidraw.
- Exported the n8n workflow as a JSON file.
- Added project documentation and test records.

### Tested
- Empty barcode requests.
- Invalid barcode requests.
- Products not found.
- Products with insufficient nutritional information.
- Nutella nutritional assessment.
- Tosh Mix Nuts and Seeds nutritional assessment.
- Coca-Cola nutritional assessment.

### Documentation
- Added README.md.
- Added test-log.md.
- Added CHANGELOG.md.
