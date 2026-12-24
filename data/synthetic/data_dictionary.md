# Synthetic ticket email data dictionary

This project uses fictional ServiceNow-style email notifications to demonstrate
an n8n workflow that stores ticket information in Excel, requests an AI
classification suggestion, and supplies the results to Power BI.

The email itself does not necessarily include department, submission channel,
or structured ticket fields. The workflow should use only information present
in the subject and body.

## Synthetic notification input

The input CSV is `tickets.csv`. It represents notification emails, not a
one-row-per-ticket master list.

| Field | Description | Example |
|---|---|---|
| `SourceMessageID` | Synthetic email identifier used to distinguish notification messages. | `<AAMkSyntheticMessage001>` |
| `ReceivedAt` | Date and time the notification was received. | `2026-01-05 09:30:00` |
| `EmailSubject` | Notification subject, including ticket number, catalogue or description, and action where present. | `RITM100001: Request Other Services: Access to HR system is assigned to you` |
| `EmailBody` | Notification body containing the available ticket description or update text. | `Please provide access to the HR system for a new team member.` |

Subjects may indicate assignment to a group, assignment to an individual, or
that an existing ticket was updated. Examples include:

- `RITM100001: Request Other Services: Access to HR system is assigned to you`
- `INC100002: Request Other Services: Finance application unavailable is updated`
- `INC100006: Outlook crashes when opening an attachment is assigned to your group`

## Values extracted by n8n

The workflow should derive these values from the subject and body. They do not
need to be present as input CSV columns.

| Derived field | Description |
|---|---|
| `TicketNumber` | Ticket identifier extracted from the subject or body, such as `INC100006` or `RITM100001`. |
| `CatalogueText` | Catalogue name or request label in the subject, when present. |
| `ShortDescription` | Brief ticket description in the subject, when it can be separated from the notification action. |
| `NotificationAction` | Assignment-to-group, assignment-to-user, update, or unknown. |
| `AISuggestedType` | AI suggestion: Incident, Service Request, Security, or Unclear. |
| `AIReason` | Brief explanation based only on the available email content. |
| `AIReviewStatus` | Suggested, Needs Review, Unclear, or Error. |
| `FirstReceivedAt` | Received time of the first notification seen for the ticket. |
| `LastReceivedAt` | Received time of the latest notification seen for the ticket. |
| `NotificationCount` | Number of distinct notification messages seen for the ticket. |
| `ProcessingStatus` | Success, Updated Existing Ticket, Duplicate Message, Extraction Error, or AI Error. |

## Deduplication and updates

`SourceMessageID` identifies an email message. `TicketNumber` identifies a ticket.
They serve different purposes.

For each incoming email, n8n should:

1. Check whether `SourceMessageID` has already been processed. If so, mark or
   skip it as a duplicate message.
2. Extract `TicketNumber` from the subject or body.
3. Check whether that `TicketNumber` already exists in the Excel ticket table.
4. If the ticket is new, add one ticket row.
5. If the ticket already exists, update the existing ticket row with the latest
   notification details. Do not add a second ticket row for the same ticket.
6. Preserve the notification count and first/last received times if the
   workflow design supports them.

The repeated `INC100002` notification in the sample input demonstrates an update
to an existing ticket. It should not increase the unique ticket count.

## AI classification

Allowed `AISuggestedType` values:

- `Incident`
- `Service Request`
- `Security`
- `Unclear`

The AI should use the available catalogue text and ticket description. It should
not use the `INC` or `RITM` prefix as proof of correct classification. Security
concerns should be routed as a possible Security report when appropriate, but
the AI must not claim that a security incident is confirmed.

A possible misclassification flag can be raised when:

- the available catalogue text indicates `Request Other Services`;
- the AI suggestion is not `Unclear`; and
- the suggestion differs from the type implied by the ticket identifier or
  other available type information, if such information is present.

Treat this as an AI-flagged item for review, not a confirmed error. If the
notification does not state the submitted ticket type, record that it is
unknown rather than inferring it from the ticket-number prefix.

## User reasons

Email content does not prove why a user chose “Request Other Services.” Do not
present an inferred reason as confirmed user feedback.

If reason analysis is added later, keep separate fields for:

- `InferredReasonCategory` — a possible explanation inferred from available text.
- `ReasonEvidence` — `User confirmed`, `Inferred from description`, or `Unknown`.
- `UserConfirmedReason` — a reason provided by the user after being asked.

## Limitations

All records are synthetic. Email notifications may omit fields, closure events,
assignment history, and user context. The workflow can classify only the content
it receives. Its results demonstrate a process and do not represent actual
ServiceNow performance or user behaviour.
