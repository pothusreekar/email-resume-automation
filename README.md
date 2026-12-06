# AI Automated Email & Resume Sender (Make.com)

An end-to-end AI automation workflow that monitors new entries in Google Sheets, generates a personalized professional email using OpenAI, updates the spreadsheet, fetches a PDF resume from Google Drive, and sends the email automatically via Gmail.

## Tech Stack
- **Automation Platform:** Make (formerly Integromat)
- **AI Model:** OpenAI (`GPT-4.1 mini`)
- **Database & Trigger:** Google Sheets
- **File Storage:** Google Drive
- **Email Delivery:** Gmail

## How the Workflow Works
1. **Trigger (`Google Sheets - Watch New Rows`):** Watches for new manager or recruiter details added to the spreadsheet.
2. **AI Generation (`OpenAI - Create a Completion`):** Reads the recipient's name and generates a tailored, polite email using structured prompt engineering.
3. **Data Logging (`Google Sheets - Update a Row`):** Writes the generated email content back into the corresponding row in Google Sheets.
4. **File Retrieval (`Google Drive - Download a File`):** Fetches the candidate's PDF resume from Google Drive.
5. **Email Delivery (`Gmail - Send an Email`):** Sends the personalized email with the PDF resume attached to the recipient.

## Workflow Architecture
![Make Workflow Screenshot](<Screenshot 2026-12-06 133648.png>)

## How to Use This Blueprint
1. Download the `.json` blueprint file from this repository.
2. Open Make and create a **New Scenario**.
3. Click **`...` (More)** on the bottom toolbar → **Import Blueprint** and upload the `.json` file.
4. Connect your own Google Sheets, OpenAI, Google Drive, and Gmail accounts.
