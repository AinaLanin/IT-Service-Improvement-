# n8n workflow

This folder will contain the n8n workflow used to process synthetic ticket data.

## Planned workflow
This project uses synthetic ServiceNow-style ticket emails to demonstrate a repeatable classification and reporting process.

A synthetic new-ticket email is received by an n8n workflow.
n8n extracts the ticket number, received date, subject, description, submitted type, and catalogue item.
Before adding a notification to the Excel ticket list, n8n checks whether its`TicketNumber` already exists. If it exists, the workflow treats the email as an update and does not append a duplicate ticket row. If it does not exist, the workflow adds it as a new ticket. The email subject may say “is updated,” “is assigned to you,” or “is assigned to your group”; the ticket number is the deduplication key.

AI reviews the available ticket information and suggests whether the ticket appears to be an Incident, Service Request, Security ticket, or Unclear.
n8n saves the AI suggestion, explanation, and review status to the Excel table.
Power BI reads the table and reports monthly ticket volumes and AI-suggested misclassification patterns.
AI results are suggestions based on the supplied synthetic data. They are not confirmed classifications or evidence of why real users selected a service.

