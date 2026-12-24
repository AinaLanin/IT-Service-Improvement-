# n8n workflow

This folder contains the design and exported workflow for processing synthetic
ServiceNow-style email notifications.

## Workflow objective

Demonstrate how incoming ticket notifications can be processed consistently,
reviewed for possible “Request Other Services” misclassification, and reported
in Power BI.

All email examples and ticket data are synthetic. The workflow does not connect
to an employer’s Outlook or ServiceNow environment.

## Planned workflow

1. Read a synthetic notification email from the project input.
2. Check whether its `SourceMessageID` has already been processed.
3. Extract the ticket number from the subject or body.
4. Check the Excel ticket table for that ticket number.
5. If the ticket is new, add one row to Excel.
6. If the ticket already exists, update that row with the latest notification
   details instead of adding a duplicate ticket.
7. Identify notifications whose subject includes `Request Other Services`.
8. Ask AI to suggest a type: Incident, Service Request, Security, or Unclear.
9. Save the suggestion, explanation, and processing status in Excel.
10. Make the Excel table available as a source for Power BI reporting.

## Important handling rules

- `SourceMessageID` identifies a notification email; `TicketNumber` identifies
  the ticket. Check both for duplicates.
- Keep one ticket row per unique ticket number. A later notification updates
  that ticket’s row.
- Do not use an `INC` or `RITM` prefix as proof that a ticket’s classification
  is correct.
- If the email does not state the submitted ticket type, record it as unknown.
- AI results are suggestions and must not be presented as confirmed
  misclassification.
- Do not claim to know why a user selected “Request Other Services” unless the
  user’s reason was actually collected.

## Planned files

- `workflows/monthly_ticket_review.json` — exported n8n workflow.
- `setup.md` — setup instructions, required nodes, and configuration notes.

