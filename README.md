# AI-Powered Lead Generation and Outreach Automation

Author: Muhammad Ali Siddique

## Overview
This repository contains an n8n workflow that implements an end-to-end AI powered lead generation and outreach pipeline. The workflow scrapes prospect data via Apollo/Apify, enriches and analyses company and profile data using Relevance AI and Perplexity, and generates personalized outreach using GPT-4 via LangChain integration. Final email drafts are sent through Gmail or SendGrid and results are logged to Google Sheets.

## Tools and APIs
- n8n
- Python for helper scripts and custom logic
- Apify Apollo scraper (Apollo.io)
- Relevance AI
- Perplexity.ai
- OpenAI GPT-4 via LangChain
- Google Sheets
- Gmail API or SendGrid

## Files
- `workflow/My_workflow_3.json` - n8n workflow export, import into n8n to run
- `docs/overview.md` - architecture notes and run instructions
- `.gitignore` - sensitive file ignore list

## How to import into n8n
1. Open your n8n instance, or sign up at https://n8n.io and access your workspace.  
2. Click the hamburger menu, choose Workflows, then Import from file.  
3. Choose `workflow/My_workflow_3.json`. n8n will load the nodes and configuration.  
4. Review nodes that require credentials or API keys, and replace any placeholder tokens with your own keys in n8n Credentials.  
5. Test workflow using a manual trigger or Test mode. Do not run the workflow in production until all credentials are set and rate limits verified.

## Security and privacy
- Do not commit API keys or tokens to this repository. Remove or replace them in the JSON before committing, or keep the repo private.  
- The workflow may include placeholders for API tokens. Always use n8n Credentials to store secrets.

## License
Use this project as a portfolio example. If you want a license added, add `LICENSE.md`.

