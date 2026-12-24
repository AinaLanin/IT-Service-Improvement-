# Project Scope

## Purpose

Analyze ticket misclassification to understand why users select “Other Services” and guide improvements to the IT service catalogue.

## Problem

Users may choose “Other Services” when they cannot find the right catalogue item or are unsure whether their issue is an incident, a service request, or a security concern. This can send tickets through the wrong process, affect the applicable SLA, and create extra triage work for IT Support.

## Main measure

The main measure is the percentage of reviewed “Other Services” tickets confirmed as misclassified:

Confirmed misclassified “Other Services” tickets ÷ reviewed “Other Services” tickets × 100

Report the count and review coverage alongside the percentage.

## Questions to investigate

- Which ticket types are most often submitted through “Other Services”?
- What reasons may explain users’ choice of “Other Services”?
- Do patterns differ by department, channel, or month?
- What catalogue wording, search guidance, or guided questions could help users choose correctly?

## Planned method

Use synthetic ServiceNow-style ticket and notification data. An n8n workflow will prepare the data and create suggested review categories. Power BI will show the results and monthly trends.

AI or rule-based suggestions will remain separate from human-confirmed review outcomes. Reasons inferred from descriptions will be labelled as inferred, not confirmed user feedback.

## Out of scope

This project will not connect to an employer’s ServiceNow or Outlook environment. Synthetic findings will not be presented as real organizational performance.

## Success criteria

- A repeatable synthetic data workflow runs in n8n.
- Data quality and duplicate checks are documented.
- The dashboard shows the misclassification rate with counts and review coverage.
- Findings lead to specific, evidence-based catalogue improvement recommendations.
