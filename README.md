# ICP Lead Generation AI Agent 🎯

An n8n workflow that runs daily, searches the web for companies matching an Ideal Customer Profile (ICP), skips a 1,820-company exclusion list, and saves up to 10 scored leads with a tailored outreach message.

![Workflow](docs/workflow.png)

## How it works
1. A schedule trigger runs at 9:00 AM.
2. It reads the ICP, the exclusion list and existing leads from Google Sheets.
3. An AI agent searches the web with the Tavily API, scores each company and drafts a message.
4. A structured output parser enforces a 7-field JSON schema.
5. Leads are appended or updated in Google Sheets, matched on website.

## Tech stack
n8n · OpenRouter · Tavily Search API · Google Sheets

## Setup
1. In n8n, import `workflow.json`.
2. Add Google Sheets and OpenRouter credentials, and paste your Tavily key into the `api_key` parameter of the `google_search` node.
3. Create a spreadsheet with three tabs: `ICP`, `Excluded_Companies`, `Leads`, then replace `YOUR_SPREADSHEET_ID` and check the tab names in each Google Sheets node.

## Limitations
Decision-maker names and company details are inferred from public search results, so check them before contacting anyone.

Full details and test cases: [documentation](docs/documentation.pdf).

▶️ [Watch the demo](https://drive.google.com/file/d/1sh2zxUWbDnCG_Ys_aMjOzC3omGGYstSl/view?usp=drive_link)

**Author:** Adel Shaaban Abdelmohsen
