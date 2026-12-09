# Fresha API integration and MCP server: connect Fresha to ChatGPT, Claude and any AI agent

Fresha API integration and MCP server, unofficial, by Cotlet. Your AI works in your own signed-in Fresha account: the calendar, appointments, clients, client notes, sales, team pay reports and services, on the same screens your login opens. Cotlet has 17 ready Fresha tools for AI agents, and the Cloud Browser does the rest. No developer and no Fresha API key needed. Cotlet is independent and is not affiliated with Fresha.

**Does Fresha have an API or an MCP server?** Fresha has no public API, no developer portal and no webhooks for businesses (checked 22 Nov 2026). Its paid Data connector add-on copies data to analytics tools. Fresha's ChatGPT and Claude apps and its public MCP server, launched in August 2026, are for clients who search and book, not for running your business. Fresha has no Zapier app; it syncs with Xero and QuickBooks.

## What salon, barbershop and spa owners ask their AI to do in Fresha

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Tomorrow's bookings | "Who is booked tomorrow, per team member, and where are the gaps?" | Every evening |
| Morning summary | "Summarize new bookings, cancellations and no-shows since yesterday." | Every morning |
| Lapsed clients | "Find clients who have not booked for 90 days and draft a win-back message for each. Send nothing yet." | Weekly |
| Fill a cancelled slot | "Tomorrow's 11:00 cancelled. List waitlist clients who could take it and draft a message to the first one." | When a slot opens |
| Client notes | "Add these notes from today's appointments to each client's profile. Show me before you save." | After each day |
| Marketplace fee check | "List this month's new clients charged the marketplace fee, with how they booked, so I can check the charges." | Monthly |
| Team pay | "Run the Pay Summary report for last week and total hours, services and tips per team member." | Every week |
| Accounting export | "Download this month's sales and payments summary for my accountant." | Monthly |
| Sales and clients to a spreadsheet | "Export this month's appointments, sales and new clients to a spreadsheet." | Daily or monthly |
| Bulk price change | "Raise all colour services by 5% and show me the new prices before you save." | When prices change |
| Import from an old system | "Import the clients in this CSV from my old booking system." | Once |
| Leaving Fresha | "Download my clients, appointments and sales before I move." | Once |

Your AI asks you before it sends, books, cancels or changes anything. Payments and refunds stay in your hands: Cotlet refuses payments.

## Your own Fresha API, built with Cotlet

Fresha gives businesses no public API. With Cotlet you build your own: your AI does the job once in your Cloud Browser, you save it as an endpoint, and you call it from Google Sheets, Power BI, GoHighLevel, Klaviyo, Mailchimp, n8n, Make, Zapier, your own code.

Examples you can build in a few minutes (none of them exists until you build it):

| Endpoint you build | What it returns or does |
|---|---|
| `bookings-for-day` | appointments for a date, with client, service, team member and time |
| `new-bookings` | bookings, cancellations and no-shows since a date |
| `lapsed-clients` | clients with no booking for a number of days |
| `open-slots` | free slots per team member for a date |
| `sales-summary` | sales, payments and tips for a period |
| `team-pay-summary` | hours, services and tips per team member for a period |
| `clients-export` | clients with contact details, first visit and last visit |
| `new-clients-source` | new clients in a period with how they booked |
| `add-client-note` | adds a note to a client's profile (writes only after you allow it) |
| `book-appointment` | books an appointment for a client and service (writes only after you allow it) |

Call it with your Cotlet API key, JSON in and JSON out:

```bash
curl -X POST https://cotlet.dev/api/v1/custom/bookings-for-day \
  -H "Authorization: Bearer $COTLET_API_KEY" -H "Content-Type: application/json" -d '{}'
```

Limits: one call runs up to 90 seconds, writes wait for your consent, payments are blocked. Start here: https://cotlet.dev/app/custom-api/new?app=fresha

## Connect in 2 minutes

Sign up at https://cotlet.dev, sign in to Fresha once in your Cloud Browser, then add Cotlet to your AI.

### Claude

Settings → Connectors → Add custom connector, paste `https://cotlet.dev/mcp/v1` and sign in with Cotlet.dev.

### ChatGPT

Open Plugins in ChatGPT, choose Create as a plugin, paste `https://cotlet.dev/mcp/v1` and sign in with Cotlet.dev. No API key needed.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Fresha tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"fresha":{"command":"uvx","args":["fresha-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t fresha-mcp .
docker run -i --rm -e COTLET_API_KEY fresha-mcp
```

Tools: `fresha_guide`, `fresha_status`, `fresha_open`, `fresha_read`, `fresha_click`, `fresha_type`, `fresha_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install fresha-mcp        # or run it once: uvx fresha-mcp connect
fresha-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 fresha_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 fresha_agent.py status    # is Fresha ready in your Cotlet.dev account
python3 fresha_agent.py guide     # Fresha screens and sign-in link
python3 fresha_agent.py read      # open Fresha, read the page, close the browser
python3 fresha_agent.py tools     # list Cotlet.dev tools
python3 fresha_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Fresha

These are real jobs Fresha users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Fresha account.

### Connect to other tools

#### How do I connect Fresha to GoHighLevel so new bookings, cancellations and completed appointments update my contacts?

Yes. Fresha has no Zapier app and no public API. With Cotlet, your agent reads new, cancelled and completed appointments in your signed-in Fresha account and updates the matching contacts in GoHighLevel, both signed in in your Cloud Browser. Nothing changes until you say yes.

Ask your agent: "Read today's new, cancelled and completed Fresha appointments and update each client's contact in GoHighLevel with the status and date."

As an API endpoint: Yes. Save the appointment check as an endpoint in Cotlet and call it every hour from n8n, Make or Zapier to keep GoHighLevel up to date.

#### How do I connect Fresha to QuickBooks or Xero so my accountant stops asking for exports?

Yes. Fresha has its own Xero and QuickBooks syncs for sales, payments, payouts, fees and team pay. With Cotlet, an automation reads your Fresha reports every day, enters the totals in QuickBooks or Xero and flags what does not match. Nothing is changed until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Read last week's Fresha sales and payments report and list anything that is missing in QuickBooks. Do not enter anything yet."

As an API endpoint: Yes. Save the weekly sales read as an endpoint in Cotlet and call it from n8n, Make or Zapier to send the figures to your accountant.

#### How do I get my Fresha sales and client data into Google Sheets or Power BI every day?

Yes. Fresha's Data connector is a paid add-on that copies data to Snowflake. With Cotlet, your agent reads the sales and appointments in your signed-in Fresha account and adds the rows to a Google Sheet that Power BI can read.

Ask your agent: "Read yesterday's Fresha sales and appointments and add one row per sale to my Google Sheet."

As an API endpoint: Yes. Save the daily read as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to append rows to Google Sheets.

#### How do I sync my Fresha calendar with Google Calendar and my iPhone calendar, and why doesn't it update?

Yes. Fresha can link an external calendar both ways (Google, Apple, Outlook). When it does not update, Cotlet's agent reads your upcoming Fresha appointments and your Google Calendar, both signed in in your Cloud Browser, and lists the ones that are missing or different. An automation can run this check every day in the cloud. It only reads.

Ask your agent: "Compare my Fresha appointments for the next 7 days with my Google Calendar and list any that are missing or have a different time."

As an API endpoint: Yes. Save the comparison as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to get the list by email.

#### How do I connect Fresha to Klaviyo or Mailchimp so people who booked off-site get emails?

Yes. With Cotlet, your agent reads new clients and their latest bookings in your signed-in Fresha account and adds them to your Klaviyo or Mailchimp list. Nothing changes until you say yes.

Ask your agent: "Take Fresha clients added this week and add each one to my Mailchimp audience with name, email and last service."

As an API endpoint: Yes. Save the new-client read as an endpoint in Cotlet and call it daily from n8n, Make or Zapier to update Klaviyo or Mailchimp.

#### Can I track Google Ads or Meta Ads conversions from Fresha bookings?

Partly. Fresha lists Meta Pixel and Google Analytics integrations on its pricing page. With Cotlet, your agent reads new bookings in your Fresha account and the conversion numbers in your signed-in Meta Ads or Google Ads, and puts both in a Google Sheet by day. It cannot tell which ad brought each booking.

Ask your agent: "List Fresha bookings from the last 30 days with date, service, price and how the client booked, in one table."

As an API endpoint: Yes. Save the bookings read as an endpoint in Cotlet and call it weekly from n8n, Make or Zapier to update your ads sheet.

### Calendar and clients

#### Can ChatGPT or Claude read my Fresha calendar and tell me who is booked tomorrow?

Yes. Fresha's own ChatGPT and Claude app is for your clients, not for your calendar. With Cotlet, ChatGPT or Claude opens your signed-in Fresha calendar and tells you who is booked tomorrow, with service, time and team member.

Ask your agent: "Read tomorrow's Fresha calendar and list each booking with time, client, service and team member."

As an API endpoint: Yes. Save the read as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier to email you tomorrow's list.

#### Can an AI answer my clients' messages and write notes on their Fresha profile for me?

Yes. Fresha's AI Concierge replies to client messages on a paid plan. With Cotlet, your agent reads a client's profile and recent visits in Fresha, replies to the message and adds the note on the profile. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Read this client's Fresha profile and last visits, draft a reply to her message and add a short note to her profile. Show me both first."

#### Can AI be my receptionist for Fresha: answer calls, book into my calendar and reply to reviews?

Partly. Fresha's AI Concierge answers calls and messages and books into your calendar on a paid plan. Cotlet does not answer calls. With Cotlet, your agent reads new reviews in Fresha and posts each reply. Nothing is published until you say yes to the rule once. After that it runs on its own.

Ask your agent: "List my new Fresha reviews and draft a short, friendly public reply for each one."

As an API endpoint: Yes. Save the review read as an endpoint in Cotlet and call it daily from n8n, Make or Zapier, for example to connect a voice assistant of your own.

#### Can AI fill a slot in Fresha automatically when someone cancels, from my waitlist?

Yes. Fresha has a waitlist screen where clients wait for an open slot. With Cotlet, an automation checks for cancellations every 15 minutes, finds waitlist entries that fit the slot and sends a message to the first one. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Check today's Fresha cancellations, find waitlist entries that fit each open slot and draft a message for the best match."

As an API endpoint: Yes. Save the cancellation check as an endpoint in Cotlet and call it every 30 minutes from n8n, Make or Zapier.

### Win-backs and fees

#### Can AI find my lapsed clients in Fresha and send them a win-back message?

Yes. Fresha has blast campaigns and a Client insights report on its own. With Cotlet, an automation finds clients with no visit in 60 days and nothing booked, and sends each a personal message every week. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Find Fresha clients with no visit in 60 days and no future booking, and draft a short win-back message for each."

As an API endpoint: Yes. Save the lapsed-client list as an endpoint in Cotlet and call it monthly from n8n, Make or Zapier.

#### Can AI check which clients I was charged the 20% Fresha marketplace fee for even though they came from my own link?

Yes. Fresha lets you download your invoices and fees. With Cotlet, your agent reads those fee lines and the client records in your signed-in Fresha account and lists the clients you think were charged wrongly, so you can send them to Fresha support. An automation can repeat it each month in the cloud. It only reads.

Ask your agent: "Read my Fresha fee invoices for last month and list each client charged a marketplace fee, with date and amount."

As an API endpoint: Yes. Save the fee read as an endpoint in Cotlet and call it monthly from n8n, Make or Zapier.

### Money and team pay

#### Can AI prepare my year-end tax summary from Fresha so it matches my P&L?

Yes. Fresha exports reports as PDF, CSV or XLSX and lets you download invoices and fees. With Cotlet, your agent reads those reports for the whole year, and your P&L if it is in QuickBooks signed in in the same browser, and builds one summary table that shows the differences. It is not tax advice.

Ask your agent: "Read my Fresha sales, tips, fees and refunds for this year and build one summary table by month."

As an API endpoint: Yes. Save the yearly read as an endpoint in Cotlet and call it from n8n, Make or Zapier when your accountant asks.

#### How do I run Fresha team pay from the Pay Summary report each week without paying for the Team Pay add-on?

Yes. With Cotlet, your agent reads the Pay Summary report in your signed-in Fresha account and gives you pay per team member as a table or a Google Sheet. Cotlet does not pay anyone.

Ask your agent: "Read this week's Fresha Pay Summary report and give me pay per team member in one table."

As an API endpoint: Yes. Save the pay read as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### How do I change prices for all my Fresha services at once, including appointments already booked?

Yes. Fresha's catalog has bulk edit for service prices. With Cotlet, your agent also opens the appointments already booked and changes each price in your signed-in account. Nothing is changed until you say yes. Then it does the whole list itself.

Ask your agent: "List every upcoming Fresha appointment for the haircut service and show the new price at 45. Wait for my OK before changing anything."

### Exports, imports and leaving

#### How do I export all my clients, appointments and sales from Fresha to CSV every month as a backup?

Yes. Fresha exports the client list from Clients and reports as PDF, CSV or XLSX, one screen at a time by hand. With Cotlet, your agent does each export in your signed-in account and saves the files for you.

Ask your agent: "Export my Fresha client list, this month's appointments and sales to separate CSV files."

As an API endpoint: Yes. Save the export as an endpoint in Cotlet and call it on the first of each month from n8n, Make or Zapier.

#### I'm leaving Fresha. How do I take my clients, consultation forms and reviews with me?

Yes. Fresha exports the client list and reports, but its help centre shows no export for forms and reviews. With Cotlet, your agent opens each client form and review in your signed-in account and saves the text to files you keep, with the client list as a CSV. It only reads.

Ask your agent: "Save every Fresha client form and review to files, one per client, plus the client list as CSV."

#### How do I import my client list and services into Fresha from my old booking system?

Yes. Fresha imports client lists and products, but its help centre shows no import for services. With Cotlet, your agent adds the services one by one from your spreadsheet. Nothing is created until you say yes. Then it adds the whole list itself.

Ask your agent: "Take the services in this spreadsheet and add each one to Fresha with its price and duration. Show me the first five first."

#### How do I get a morning summary of new Fresha bookings and update my records from a spreadsheet automatically?

Yes. With Cotlet, your agent reads yesterday's new bookings in your signed-in Fresha account and gives you a short summary. It can also update client details from a spreadsheet. Nothing changes until you say yes.

Ask your agent: "Summarise Fresha bookings made since yesterday, then update client phone numbers from my spreadsheet. Show me the changes first."

As an API endpoint: Yes. Save the summary as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to get it by email.

## Questions from Fresha business owners
**Can ChatGPT or Claude read my Fresha calendar?**

Fresha's own ChatGPT and Claude apps are for clients who book. With Cotlet, ChatGPT and Claude work in your own business account: they read your calendar, clients and sales, and tell you who is booked tomorrow.

**Does Fresha work with Zapier or Make?**

Fresha has no Zapier app and no public API. With Cotlet you build your own Fresha endpoints, such as `new-bookings` or `clients-export`, and call them from Zapier, Make or n8n.

**How do I connect Fresha to GoHighLevel?**

Call your `new-bookings` endpoint from a GoHighLevel or n8n workflow on a schedule, so new bookings, cancellations and completed appointments update your contacts.

**How do I get Fresha sales and client data into Google Sheets or Power BI every day?**

Build `sales-summary` and `clients-export` endpoints once, then load them into Google Sheets or Power BI on a schedule.

**How do I connect Fresha to Klaviyo or Mailchimp?**

A `clients-export` or `new-bookings` endpoint feeds Klaviyo or Mailchimp, so clients who booked get your emails without a manual export.

**Can AI fill a cancelled slot from my waitlist?**

Your AI lists who could take the slot and drafts the message. It books only after you say yes.

**Can AI check which clients I paid the marketplace fee for?**

It lists the new clients charged the fee in a period, with how they booked, so you can check each charge with Fresha.

**How do I export all my Fresha data every month as a backup?**

Your AI downloads every report and list your login can export: clients, appointments and sales. A `clients-export` endpoint can run it on a schedule.

**I'm leaving Fresha. How do I take my clients with me?**

Your AI exports your client list, appointments and sales your login can see, as spreadsheets for your new system.

**Is Cotlet affiliated with Fresha?**

No. Cotlet is independent and not affiliated with Fresha.

## Find it on

- [Fresha MCP server on Cotlet.dev](https://cotlet.dev/integrations/fresha-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=fresha&utm_content=find)
- [Fresha API with Cotlet](https://cotlet.dev/integrations/api/fresha?utm_source=github&utm_medium=readme&utm_campaign=fresha&utm_content=find)
- [Does Fresha have an API or MCP server?](https://cotlet.dev/api-status/fresha?utm_source=github&utm_medium=readme&utm_campaign=fresha&utm_content=find)
- [PyPI package fresha-mcp](https://pypi.org/project/fresha-mcp/)

## More salon, spa and booking apps on Cotlet

- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [Zenoti MCP](https://github.com/cotlet-connect/zenoti-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [StyleSeat MCP](https://github.com/cotlet-connect/styleseat-mcp)
- [Salonized MCP](https://github.com/cotlet-connect/salonized-mcp)
