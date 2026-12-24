# Synthetic ticket data dictionary

The planned `tickets.csv` file contains fictional ticket submissions. It will be used to analyze tickets submitted through “Other Services.”

| Field | Description | Example |
|---|---|---|
| `TicketID` | Unique synthetic ticket identifier | `SYN-0001` |
| `CreatedAt` | Ticket creation date and time | `2026-01-05 09:30:00` |
| `Department` | Fictional requester department | `Finance` |
| `Channel` | How the ticket was submitted | `Service Portal` |
| `SubmittedType` | Ticket type selected at submission | `Service Request` |
| `CatalogueItem` | Selected catalogue item | `Other Services` |
| `ShortDescription` | Fictional summary of the issue | `Unable to sign in to my computer` |
| `LikelyCorrectType` | Expected type for the synthetic example | `Incident` |
| `ReasonCategory` | Simulated reason for choosing the catalogue item | `Could not find suitable service` |
| `ReasonSource` | Whether the reason is known or inferred | `Synthetic scenario` |
| `SupportAction` | Simulated support outcome | `Recreated as Incident` |
| `ReplacementTicketID` | ID of replacement ticket, when applicable | `SYN-1001` |
| `ReviewStatus` | Status of classification review | `Confirmed` |
| `ReviewMinutes` | Simulated time spent reviewing the ticket | `8` |

## Classification values

Use these ticket types:

- `Incident`
- `Service Request`
- `Security`

Use `Unclear` for `LikelyCorrectType` when the description does not provide enough information.

## Reason evidence

Ticket descriptions do not establish why a user chose “Other Services.” Do not present an inferred reason as confirmed user feedback.

Keep the reason and its evidence separate:

- `InferredReasonCategory` — a possible explanation suggested by the ticket description.
- `ReasonEvidence` — `User confirmed`, `Inferred from description`, or `Unknown`.
- `UserConfirmedReason` — the reason provided by the user, if they were asked and responded.
