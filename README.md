# Customer Support - v2 (classifier fix)

## Overview
This n8n workflow automates the triaging and handling of customer support requests. It captures support tickets via Webhook, classifies the message intent using OpenAI, and routes the ticket to the appropriate team (Technical or Billing) while alerting staff on Slack and sending confirmation emails.

## Nodes Used
- **Webhook - New Support Request**: Receives incoming support requests.
- **OpenAI - Classify Message**: Analyzes and categorizes the ticket.
- **Code - Parse Category**: Formats the AI output for decision branching.
- **IF - Technical / Billing**: Conditional logic routing for different ticket types.
- **Gmail**: Sends confirmation emails and notifies respective teams.
- **Slack - Alert Support Team**: Alerts staff of new high-priority tickets.
- **RespondToWebhook**: Acknowledges successful ticket reception.

## Setup Requirements
- OpenAI API credentials
- Gmail credentials
- Slack credentials
