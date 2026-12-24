# Synthetic ticket email data dictionary

This file defines the fields used by the project’s synthetic email-to-reporting workflow.

Synthetic ticket notification emails are processed by n8n. The workflow extracts available ticket details, appends them to an Excel table, obtains an AI classification suggestion, and writes the suggestion back to the table for Power BI reporting.

All records and email content are fictional. AI classifications are suggestions based on the available information, not confirmed ticket types or evidence of user intent.

## Excel table fields

| Field | Description | Example |
|---|---|---|
| `TicketNumber` | Synthetic ticket identifier from the notification. The prefix is not used as proof of ticket type. | `INC100001` |
| `ReceivedAt` | Date and time the notification email was received. | `2026-01-05 09:30:00` |
| `EmailSubject` | Subject line of the synthetic notification email. | `New ticket: INC100001` |
| `EmailBody` | Synthetic email content containing the ticket details available for review. | `User cannot sign in to their computer.` |
| `SubmittedType` | Ticket type stated in the email or source data, when available. | `Service Request` |
| `CatalogueItem` | Catalogue item stated in the email or source data, when available. | `Other Services` |
| `Department` | Requester department, when included in the synthetic notification. | `Finance` |
| `Channel` | Submission channel, when included in the synthetic notification. | `Service Portal` |
| `AISuggestedType` | AI’s suggested classification based on available ticket information. | `Incident` |
| `AIReason` | Brief explanation of the AI suggestion, based only on available content. | `The description reports an existing service is unavailable.` |
| `AIConfidence` | AI confidence value, if provided by the selected AI service. Leave blank if unavailable. | `0.86` |
| `AIReviewStatus` | Processing or review state of the AI result. | `Needs Review` |
| `ProcessedAt` | Date and time n8n completed AI classification. | `2026-01-05 09:31:12` |
| `ProcessingStatus` | Whether the notification was processed successfully. | `Success` |
| `ProcessingError` | Error details if extraction or classification failed. Blank when successful. | |
| `SourceMessageID` | Synthetic unique email identifier used to detect duplicate notifications. | `MSG-000001` |

## Allowed AI suggested types

Use these values for `AISuggestedType`:

- `Incident`
- `Service Request`
- `Security`
- `Unclear`

Use `Unclear` when the email does not provide enough information for a useful suggestion. The AI must not treat a security concern as a confirmed security incident.

## AI review status

Use these values for `AIReviewStatus`:

- `Suggested` — a classification suggestion was generated.
- `Needs Review` — the result should be checked by a person.
- `Unclear` — available information was insufficient.
- `Error` — AI classification did not complete successfully.

## Processing status

Use these values for `ProcessingStatus`:

- `Success`
- `Duplicate`
- `Extraction Error`
- `AI Error`

Keep failed or duplicate records visible for troubleshooting rather than silently discarding them.

## Classification and ticket identifiers

`TicketNumber` is an identifier only. An `INC` or `RITM` prefix must not be treated as proof that the ticket is correctly classified. Classification analysis should compare `SubmittedType` with `AISuggestedType`, while preserving both values.

A suggested mismatch can be flagged when:

- `CatalogueItem` is `Other Services`;
- `SubmittedType` is available;
- `AISuggestedType` is not `Unclear`; and
- `AISuggestedType` differs from `SubmittedType`.

This is an AI-flagged potential misclassification, not a confirmed error. Report it as a suggestion until a human reviewer validates it.

## Reason and user intent

Ticket text does not establish why a user chose “Other Services.” Do not infer a user’s reason and present it as confirmed feedback.

If the project later includes reason analysis, keep these separate fields:

- `InferredReasonCategory` — a possible explanation inferred from the available description.
- `ReasonEvidence` — `User confirmed`, `Inferred from description`, or `Unknown`.
- `UserConfirmedReason` — a reason provided by the user after being asked.

For the current automated workflow, AI reasoning explains its classification suggestion only. It does not claim to know the user’s reason for selecting a catalogue item.

## Data limitations

Synthetic notifications may omit fields, updates, assignment history, or ticket closure information. The workflow can classify only the information it receives. Missing information should remain blank or be marked `Unclear`; it should not be invented.

This project demonstrates a synthetic workflow. Its results do not represent real ServiceNow performance or real user behaviour.
