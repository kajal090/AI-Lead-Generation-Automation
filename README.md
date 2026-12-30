# AI-Powered Lead Generation & Email Automation

## About the Project

This project automates lead generation and qualification using n8n, OpenAI GPT-4o-mini, Google Sheets, and Gmail.

It receives customer inquiries, analyzes them using AI, classifies leads into Hot, Warm, and Cold categories, stores the results in Google Sheets, and sends automated emails to Hot Leads.

## Technologies Used

- n8n – Workflow Automation
- OpenAI GPT-4o-mini – AI Lead Classification
- Google Sheets – Data Storage
- Gmail – Automated Email
- JavaScript – JSON Parsing
- Webhooks – Data Collection

## Workflow

Webhook → Edit Fields → OpenAI → Code → Google Sheets → IF → Gmail

## Key Features

1. Automated lead collection.
2. AI-powered lead qualification.
3. Hot, Warm, and Cold classification.
4. Structured JSON data extraction.
5. Automatic Google Sheets storage.
6. Automated Gmail communication for Hot Leads.

## Sample AI Result

```json
{
  "lead_category": "Hot",
  "reason": "Customer is interested in starting immediately."
}
```

## Testing

- Webhook tested with sample customer data.
- OpenAI successfully classified a sample lead.
- JavaScript Code node successfully parsed the AI response.
- Google Sheets successfully stored lead information.
- Gmail successfully sent a test email.


## Author

Created as an AI workflow automation portfolio project.
