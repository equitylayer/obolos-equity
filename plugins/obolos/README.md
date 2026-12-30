# obolos

The obolos plugin for Claude Code. Incorporate a Delaware company with Claude, and it runs on obolos from the day it is filed: cap table, share issuance, SAFEs, rounds and a data room. Claude also answers from your obolos account: the companies you work in, your holdings and rounds, data rooms and messages.

## How it works

The plugin has two parts:

- **The obolos connector**, an MCP server run by obolos. Claude asks it about your companies, holdings, rounds, data rooms and messages, and through it starts forming a company. It acts for you alone and sees only what you can see in obolos.
- **The obolos skill**, which teaches Claude the obolos CLI and `@obolos/sdk` for what the connector does not do: issuing shares, running a round and other changes to a company. It asks you before anything is sent.

Signing in:

1. Claude opens obolos in your browser.
2. You sign in and approve what Claude may do: read, form companies, messages, save issuances, send documents, and run a firm's forms, people and reminders if you work at one.
3. obolos gives Claude a key for this connection alone. You can end it at any time in obolos, under your name › Assistants.

## Installation

```
/plugin marketplace add equitylayer/obolos-equity
/plugin install obolos@obolos-equity
```

Restart Claude Code, then run `/mcp` and sign in to obolos.

The skill installs the obolos CLI the first time it needs it: `npm install -g obolos`, with Node 22.12 or later.

### Try it out

- "Form a Delaware C-Corp for me and my cofounder, with four-year vesting."
- "What's on my To do in obolos?"
- "Which rounds am I in, and what is left for me to do in each?"
- "Summarise the files in Acme's Seed data room."
- "Reply to Acme's last message: I will sign tomorrow."
- "Save a grant of 25,000 options for Grace Hopper at Acme, with employee vesting."
- "What deadlines does Acme have this quarter?"
- "Which of our firm's clients have a round closing soon?"

## Skills

| Skill | Description |
| --- | --- |
| `obolos` | Form a company and run it on obolos through the obolos CLI and `@obolos/sdk`: cap tables, share issuance, fundraising and other company workflows, each reviewed before it is sent |

## Connector tools

| Tool | What it does | Permission | Changes anything |
| --- | --- | --- | --- |
| `whoami` | Your obolos account | any | No |
| `get_profile` | The account this connection acts for, for apps that list connected accounts | any | No |
| `help` | How obolos works, from its help articles | any | No |
| `to_do` | Your To do | read | No |
| `list_companies` | Your companies and holdings | read | No |
| `get_company` | One company you work in: cap table, grants, vesting, SAFEs, notes, rounds, distributions, issuances, updates, billing | read | No |
| `get_rounds` | A company's rounds, or one with its spots and offers and who has signed | read | No |
| `get_exercises` | A company's option exercises in progress | read | No |
| `get_votes` | A company's votes, or one with its matters and results | read | No |
| `get_transfers` | A company's transfer rules, and the transfer notices nobody has answered | read | No |
| `get_treasury` | A company's treasury: its balance, what is free and what is set aside | read | No |
| `get_compliance` | The compliance rules in force at a company | read | No |
| `get_calendar` | The legal duties and deadlines of a company, or yours and those of every company you can view | read | No |
| `prepare_issuance` | Saves shares, a grant, a warrant, a SAFE or a note for you to issue in obolos | save issuances | Adds a saved issuance |
| `get_portfolio` | Your holdings, convertibles, grants and vesting | read | No |
| `list_deals` | The rounds that are your deals | read | No |
| `get_deal` | One round: its terms, where you stand, your spot or offer | read | No |
| `list_documents` | The files of a data room you can read | read | No |
| `read_document` | One data room file | read | No |
| `get_read_page` | More rows of a list an answer cut short | read | No |
| `hold_files` | Sends documents you attached in the chat to obolos, where they wait for you to check and add them; works in apps that can send files | documents | Adds waiting documents |
| `list_threads` | Your conversations | messages | No |
| `read_thread` | One conversation | messages | No |
| `send_message` | Sends a message for you | messages | Adds a message |
| `formation_options` | What forming a company takes, with prices | form companies | No |
| `request_formation` | Asks obolos to form a company | form companies | Adds a request |
| `submit_formation_details` | Gives a requested company its details | form companies | Replaces the details |
| `formation_status` | How a formation is going | form companies | No |
| `withdraw_formation` | Withdraws a request the filer does not have yet | form companies | Closes the request |
| `prepare_company_setup` | Prepares a company for obolos with its founders' shares | form companies | Replaces the prepared set-up |
| `company_setup_status` | How a company set-up stands | form companies | No |
| `vehicle_options` | What an SPV on obolos includes, with prices | form companies | No |
| `prepare_vehicle` | Saves an SPV for you to review and pay in obolos | form companies | Adds or replaces a saved SPV |
| `vehicle_status` | How your SPVs stand | form companies | No |
| `check_agent` | obolos's public check on an agent: whom it acts for | any | No |

For someone at a firm on obolos, such as a law firm:

| Tool | What it does | Permission | Changes anything |
| --- | --- | --- | --- |
| `list_firm_clients` | The client companies you work with | read | No |
| `firm_desk` | The dates and open items across your clients | read | No |
| `firm_calendar` | The legal duties and deadlines across your clients | read | No |
| `list_firm_closings` | The open rounds at your clients, with who has signed and paid | read | No |
| `get_firm_closing` | One round's closing checklist | read | No |
| `list_firm_templates` | The firm's own forms and their versions | read | No |
| `read_firm_template` | The text of one of the firm's forms | read | No |
| `read_obolos_form` | obolos's own text of a form, to compare | read | No |
| `list_firm_members` | The firm's people, their roles and the clients they are kept off | read | No |
| `firm_history` | Who did what in the firm, for a partner | read | No |
| `save_firm_template` | Saves the next version of one of the firm's forms, for a partner | firm | Adds a version; a new form is in use at once |
| `set_firm_template_in_use` | Puts a form of the firm's in use or takes it out, for a partner | firm | Changes the form your clients draft on |
| `remind_firm_client` | Reminds a client of a duty that is due | firm | Sends an email and a notice |
| `remind_round_investor` | Reminds an investor to sign or pay | firm | Sends an email and a notice |
| `invite_firm_member` | Invites a person to the firm, for a partner | firm | Sends an email invitation |
| `set_firm_member_role` | Changes a person's role in the firm, for a partner | firm | Changes the role |
| `set_firm_screen` | Keeps a person off a client, or lets them back on, for a partner | firm | Changes who sees the client |

The connector never signs, pays or issues shares. What it prepares waits for you in obolos: set-ups, SPVs, saved issuances and documents. You sign, pay and issue there, at the links it gives, or through the skill.

Some tools act at once. `send_message` sends your message, `request_formation` sends obolos your request, `submit_formation_details` gives it the details to file, and `withdraw_formation` closes one. The firm tools that save, invite, remind or change something do so as soon as they run, and Claude is told to run them only after you say yes.

## Encrypted amounts

Many amounts in obolos, such as investments, prices and grants, are encrypted to the accounts allowed to see them. The connector never receives them, so Claude cannot read them either. Where an answer has one, Claude says so and gives you the link where it opens in obolos.

## Data and privacy

The plugin collects nothing itself: it has no hooks and sends no usage data. The connector keeps what the [obolos privacy policy](https://obolos.io/privacy) describes under "Connected assistants".

## Support

legal@obolos.io
