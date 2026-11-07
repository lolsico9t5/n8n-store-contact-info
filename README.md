# STORE CONTACT INFO - n8n Automation Workflow

An automated n8n workflow that captures contact form submissions, records the contact details in Google Sheets, and sends an automated notification email via Gmail.

## 📋 Overview
This workflow automates lead capture and notification processing:
1. **Form Trigger (`On form submission`)**: Receives contact form submissions with input fields such as Name, Email, and Message.
2. **Google Sheets (`Append or update row in sheet`)**: Records or updates the contact information in a target Google Spreadsheet.
3. **Gmail (`Send a message`)**: Automatically dispatches a confirmation email or notification message upon successful form submission.

## 🏗️ Workflow Architecture
```
[ On form submission ] ──> [ Append or update row in sheet ] ──> [ Send a message ]
```

## 🛠️ Prerequisites & Credentials
- **n8n Instance**: v1.0+ recommended.
- **Google Sheets OAuth2 Credentials**: Authorized to read/write to the destination Google Sheet.
- **Gmail OAuth2 Credentials**: Authorized to send emails on behalf of your account.

## 🚀 Quick Start
1. **Import Workflow**: Download `STORE_CONTACT_INFO.json` from this repository and import it into your n8n workflow editor (`Workflows` -> `Import from File`).
2. **Configure Credentials**: Assign your Google Sheets and Gmail credentials to their respective nodes.
3. **Set Sheet ID**: Update the Google Sheet Document ID and Sheet Name in the "Append or update row in sheet" node.
4. **Activate**: Toggle the workflow status to **Active**.
