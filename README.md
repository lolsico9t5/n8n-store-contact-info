<div align="center">

  <!-- Animated Typing Header -->
  <a href="https://github.com/lolsico9t5/n8n-store-contact-info">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=26&duration=3000&pause=1000&color=FF6D5A&center=true&vCenter=true&width=720&lines=STORE+CONTACT+INFO+%E2%80%94+n8n+Workflow;Automated+Lead+Capture+%26+Sheet+Sync;Zero-Code+Form+to+Gmail+Confirmation" alt="Typing SVG" />
  </a>

  <p align="center">
    An end-to-end <strong>n8n automation workflow</strong> that captures contact form submissions, logs or updates contact records in <strong>Google Sheets</strong>, and sends an instant confirmation email via <strong>Gmail</strong>.
  </p>

  <!-- Badges -->
  <p align="center">
    <img src="https://img.shields.io/badge/n8n-v1.0%2B-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n v1.0+" />
    <img src="https://img.shields.io/badge/Google%20Sheets-Sync-34A853?style=for-the-badge&logo=googlesheets&logoColor=white" alt="Google Sheets" />
    <img src="https://img.shields.io/badge/Gmail-Auto--Reply-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail" />
    <img src="https://img.shields.io/badge/Execution-v1-0D1117?style=for-the-badge" alt="Execution v1" />
  </p>

</div>

---

## Live Product Animation

<p align="center">
  <img src="./assets/workflow-demo.svg" alt="STORE CONTACT INFO Animated n8n Workflow Diagram" width="100%" />
</p>

---

## How the Product Works

Instead of manually copying inquiry details from web forms into spreadsheets and replying one by one, this workflow connects three core nodes in a single automated pipeline:

| Step | Node Name | Node Type | What It Does |
| :--- | :--- | :--- | :--- |
| **1** | **On form submission** | `n8n-nodes-base.formTrigger` (`v2.2`) | Hosts a ready-to-use **Contact Form** with `Name`, `Email`, and `Message` fields and outputs structured JSON on every submission. |
| **2** | **Append or update row in sheet** | `n8n-nodes-base.googleSheets` (`v4`) | Uses the `appendOrUpdate` operation to log new contacts or update existing entries in your Google Spreadsheet without creating duplicate rows. |
| **3** | **Send a message** | `n8n-nodes-base.gmail` (`v2`) | Dynamically reads `{{ $('On form submission').item.json['Email'] }}` and dispatches an automated confirmation or follow-up email via Gmail. |

---

## Repository Structure

```text
n8n-store-contact-info/
├── assets/
│   └── workflow-demo.svg        # Animated product pipeline diagram
├── STORE_CONTACT_INFO.json      # Exported n8n workflow blueprint
└── README.md                    # Documentation & setup guide
