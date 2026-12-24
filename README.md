# IT-Service-Improvement
Analyze ticket misclassification to understand why users select “Other Services,” identify confusing catalogue options, and guide improvements to the IT service catalogue.

# Service Catalogue Improvement

Analyze ticket misclassification to understand why users select “Other Services,” identify confusing catalogue options, and guide improvements to the IT service catalogue.

## Project overview

Users can submit Service Desk tickets through several routes, including Microsoft Teams and the ServiceNow portal. In the portal, users may struggle to find the right catalogue item and choose “Other Services,” which allows free-text descriptions.

Some tickets submitted this way may actually be incidents, standard service requests, or security reports. Misclassification can lead to the wrong workflow or SLA, extra triage for IT Support, and a poor user experience. Support staff may need to close and recreate a ticket when its type cannot be changed.

This project uses synthetic ServiceNow-style data to analyze the problem and demonstrate how a clearer catalogue and guided submission process could improve the user experience.

## Project questions

- What percentage of reviewed “Other Services” tickets are misclassified?
- Should those tickets have been submitted as Incidents, Service Requests, or Security reports?
- Which channels, departments, or catalogue choices are associated with more misclassification?
- What reasons may explain why users selected “Other Services”?
- What catalogue or guidance changes could address those reasons?

User reasons inferred from ticket descriptions will be labelled as inferred. They will not be presented as confirmed user feedback.

## Planned approach

1. Create synthetic ticket and notification data.
2. Process and review the data using an n8n workflow.
3. Store review results in a consistent format.
4. Analyze patterns and monthly trends in Power BI.
5. Recommend service catalogue improvements based on the findings.

n8n is used to automate the demonstration data workflow. The project’s main focus is IT service improvement.

## Planned tools

- n8n
- Synthetic CSV data
- Power BI
- Python for data generation and validation
- Excel for reviewing sample records

## Planned workflow

This project uses synthetic ServiceNow-style ticket emails to demonstrate a
repeatable classification and reporting process.

1. A synthetic new-ticket email is received by an n8n workflow.
2. n8n extracts the ticket number, received date, subject, description, submitted
   type, and catalogue item.
3. n8n appends the ticket details to an Excel table.
4. AI reviews the available ticket information and suggests whether the ticket
   appears to be an Incident, Service Request, Security ticket, or Unclear.
5. n8n saves the AI suggestion, explanation, and review status to the Excel table.
6. Power BI reads the table and reports monthly ticket volumes and AI-suggested
   misclassification patterns.

AI results are suggestions based on the supplied synthetic data. They are not
confirmed classifications or evidence of why real users selected a service.

## Data and privacy

All records in this repository are synthetic. They do not represent real users, tickets, security events, or organizational results. Do not add real ticket exports, email notifications, employee details, or confidential information.

## Limitations

The synthetic analysis demonstrates a method; it cannot establish the actual misclassification rate in a real ServiceNow environment. Email notifications may also omit ticket closures or assignment history. Reliable measurement of routing and correction outcomes would require suitable authorized ticket and history exports.

## Project status

Planning and synthetic data design.
