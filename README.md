# AI-Powered Lead Generation & Email Automation

## 1. Project Overview

This project is an AI-powered lead generation and qualification workflow built using **n8n, OpenAI GPT-4o-mini, Google Sheets, Gmail, and JavaScript**.

The main purpose of this project is to automate the initial lead qualification process by analyzing customer inquiries, categorizing potential leads, storing their information, and sending automated emails to high-interest leads.

## 2. Problem Statement

Businesses often receive multiple customer inquiries through different channels. Manually reviewing each inquiry, understanding customer requirements, identifying potential customers, and responding to them can be time-consuming.

This manual process may lead to delays in responding to interested customers and make lead management less organized.

### Our Solution

To address this problem, I developed an AI-powered workflow using n8n and OpenAI.

The workflow analyzes customer messages, classifies leads into Hot, Warm, or Cold categories, stores the information in Google Sheets, and sends an automated email to Hot Leads.

The objective is to reduce repetitive manual work and make the initial lead qualification process more organized and efficient.

## 3. Technologies Used

- **n8n:** Workflow automation
- **OpenAI GPT-4o-mini:** AI-based lead classification
- **JavaScript:** Parsing AI-generated JSON responses
- **Google Sheets:** Storing lead information and classification results
- **Gmail:** Sending automated emails to Hot Leads
- **Webhook:** Receiving customer inquiry data

## 4. Workflow Architecture

The workflow is designed with the following sequence:

Webhook → Edit Fields → OpenAI → Code (JavaScript) → Google Sheets → IF Condition → Gmail

## Workflow Screenshot

The following screenshot shows the n8n workflow structure and connected automation nodes.

![AI Lead Generation Workflow](Workflow.png)

### Workflow Explanation

1. **Webhook:** Receives customer inquiry details such as name, email, company, and message.
2. **Edit Fields:** Organizes the incoming customer information into structured fields.
3. **OpenAI:** Analyzes the customer's message and classifies the lead as Hot, Warm, or Cold.
4. **Code Node:** Uses JavaScript to parse the AI-generated JSON response.
5. **Google Sheets:** Stores customer details, lead category, and classification reason.
6. **IF Condition:** Checks whether the lead category is Hot.
7. **Gmail:** Sends an automated email when the lead is classified as Hot.

## 5. Lead Classification

The AI model classifies customer inquiries into three categories:

- **Hot Lead:** A customer showing strong interest or an immediate requirement.
- **Warm Lead:** A customer showing interest but not indicating immediate action.
- **Cold Lead:** A customer showing limited interest or no clear requirement.

The classification also includes a short reason explaining the result.

## 6. Testing and Validation

The following workflow components were configured and tested in n8n Cloud:

- Webhook data collection
- AI-based lead classification
- JavaScript JSON parsing
- Google Sheets data storage
- Gmail email sending

A sample customer inquiry was used to test the lead classification process. The AI successfully classified the inquiry as a Hot Lead, and the Gmail test email was successfully received.

## 7. Project Status

The workflow components have been configured and tested individually in n8n Cloud.

The complete workflow has not yet been deployed as an active production automation.

## 8. Key Learning Outcomes

Through this project, I gained practical experience with:

- Building automation workflows using n8n
- Integrating AI models into automation workflows
- Working with webhooks and structured JSON data
- Writing JavaScript in n8n Code Nodes
- Connecting Google Sheets and Gmail
- Implementing conditional workflow logic

## Author

**AI-Powered Lead Generation & Email Automation**

Built as a practical project to explore AI-powered workflow automation using n8n and OpenAI.
