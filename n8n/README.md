# n8n workflow

This folder will contain the n8n workflow used to process synthetic ticket data.

## Planned workflow

1. Load a synthetic monthly ticket batch.
2. Validate required fields and check for duplicate ticket IDs.
3. Identify tickets submitted through “Other Services”.
4. Add a suggested ticket type and possible reason for choosing “Other Services”.
5. Save the results for human review and Power BI reporting.

Suggestions are not treated as confirmed classifications. The workflow will keep suggested values separate from reviewer-confirmed values.

## Synthetic data only

The workflow is designed for fictional project data. 
