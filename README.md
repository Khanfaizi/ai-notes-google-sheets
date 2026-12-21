# AI Document Summarizer Automation

An AI-powered document summarization workflow built using n8n, Google Drive, Google Docs, OpenAI, Wikipedia, and Google Sheets.

## Project Overview

This workflow automatically processes documents received through Google Drive, extracts their content, generates an AI-powered summary, and stores the result in Google Sheets.

## Workflow Architecture

1. **Google Drive** – Triggers the workflow when a document is received.
2. **Google Docs** – Retrieves the document content.
3. **Generate Summary AI** – Uses an OpenAI Message Model to generate a summary.
4. **Wikipedia Tool** – Provides an additional information source to the AI model.
5. **Google Sheets** – Saves the generated summary by appending a new row.

## Technologies Used

- n8n
- Google Drive
- Google Docs
- OpenAI API
- Wikipedia Tool
- Google Sheets
- AI Integration
- Workflow Automation

## Key Features

- Automated document processing
- AI-powered document summarization
- Google Drive integration
- Wikipedia tool integration
- Automatic summary storage in Google Sheets

## Workflow Screenshot

![AI Document Summarizer Workflow](ai-notes-workflow.png.png)

## Workflow Export

A sanitized n8n workflow JSON export is included in this repository.

## Project Status

Built as a practical AI automation project using n8n and multiple integrations.

## Security

API keys, credentials, tokens, and private account information are not included in this repository.
