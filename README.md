# AI Agent to Chat with Airtable and Analyze Data

An n8n workflow that enables conversational interaction with your Airtable data using AI. Ask questions in natural language, retrieve records, perform calculations, and generate visualizations.

![n8n](https://img.shields.io/badge/n8n-workflow-orange)
![Airtable](https://img.shields.io/badge/Airtable-integration-blue)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4-green)

## What It Does

- **Chat with your data**: Ask questions like "Show me all orders from last month" or "What's the average order value?"
- **Dynamic data retrieval**: Query any base and table in your Airtable account
- **Math and aggregations**: Count, sum, average, and other calculations handled automatically
- **Map visualization**: Generate geographic visualizations from address data
- **Memory**: Maintains conversation context for natural back-and-forth dialogue

## How It Works
```
User Question → AI Agent → Airtable API → Data Processing → Response
                  ↓
            OpenAI GPT-4
                  ↓
         Tools: Search, Code, Map
```

**Core Components:**

1. **AI Agent**: Processes natural language requests and decides which tools to use
2. **Get Bases**: Fetches list of available Airtable bases
3. **Get Schema**: Retrieves table structure and field types
4. **Search Records**: Queries Airtable with filters, sorting, and field selection
5. **Code Processor**: Handles math operations and generates charts
6. **Map Generator**: Creates geographic visualizations via Mapbox

## Use Case Examples

**For Real Estate Agencies:**
- "Show me all properties listed in Austin above $750K"
- "How many leads came in from Zillow this week?"
- "What's the average days on market for sold properties in California?"

**For E-commerce:**
- "Show orders where status is pending and value over $500"
- "Calculate total revenue from Q4"
- "Which products in our Denver warehouse have low inventory?"

**For Sales Teams:**
- "Show me deals closing this quarter in the Northeast region"
- "What's our pipeline value by stage?"
- "List all contacts in Texas who haven't been contacted in 30 days"

**For Operations:**
- "How many tasks are overdue across all US offices?"
- "Show projects in New York where budget exceeds $50,000"
- "Calculate average task completion time for the Chicago team"

## Setup

### Prerequisites

- n8n instance (self-hosted or cloud)
- Airtable account with API token
- OpenAI API key
- Mapbox public key (optional, for maps)

### Credentials Needed

| Service | Credential Type | Where to Get |
|---------|----------------|--------------|
| OpenAI | API Key | platform.openai.com |
| Airtable | Personal Access Token | airtable.com/create/tokens |
| Mapbox | Public Key | mapbox.com (optional) |

## Workflow Structure

The solution uses two workflows:

**Workflow 1 (Main):**
- Chat trigger receives user messages
- AI Agent processes requests
- Tools connect to Workflow 2

**Workflow 2 (Tools):**
- Executes Airtable API calls
- Handles data processing
- Generates filters and aggregations

## Filter Formula Reference

The AI generates Airtable filter formulas automatically. Supported operations:

| Operation | Description | Example |
|-----------|-------------|---------|
| `AND()`, `OR()`, `NOT()` | Logical operators | `AND({Status}='Active', {Value}>100)` |
| `SEARCH()`, `FIND()` | Text matching | `SEARCH('urgent', {Notes})` |
| `IS_BEFORE()`, `IS_AFTER()` | Date comparisons | `IS_BEFORE({Due Date}, TODAY())` |
| `LOWER()`, `UPPER()` | Case conversion | `LOWER({Name})` |
| `LEN()`, `VALUE()` | Text/number functions | `LEN({Description}) > 10` |
| `TODAY()`, `NOW()` | Date functions | `{Created} = TODAY()` |

## Potential Enhancements

Ideas for extending this workflow:

- **Slack/Telegram integration**: Chat from those platforms instead of n8n UI
- **Scheduled reports**: "Send me a summary every Monday"
- **Write-back capability**: Create/update Airtable records via chat
- **Multi-base queries**: Join data across multiple bases

## Credits

Customized and maintained by [Benjamin Adedoyin Owolabi](https://linkedin.com/in/benjamin-owolabi)

## Need This Built For Your Business?

I build custom Airtable + AI automation systems for agencies, startups, and SMBs.

📧 Email: [owolabenjade@gmail.com]
🔗 Portfolio: [github.com/Owolabenjade/awesome-n8n-templates](https://github.com/Owolabenjade/awesome-n8n-templates)

## License

MIT - Use freely, attribution appreciated.
