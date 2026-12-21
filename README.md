# Kaseya Readme - MCP servers and skills

**Find the official Kaseya Model Context Protocol (MCP) servers, tools, and skills for MSP and IT operations builders.**

## Overview

This repo provides Kaseya MCP servers that can be used to connect your AI tool of choice to the Kaseya Platform. Our MCP servers have been officially certified for Claude Desktop and Claude Code so far. _**You are welcome to connect to our servers using alternative AI tools. Note that Kaseya's setup instructions and troubleshooting guidance are designed for Claude, and we do not provide setup or troubleshooting support for other tools.**_

Kaseya MCPs serve as a connector between AI tools and Kaseya products, such as Datto RMM, Autotask PSA, and IT Glue, facilitating access to supported functionality through their APIs. MCPs include Kaseya-built skills and help automate common MSP and internal IT workflows, so you don't have to build and maintain everything yourself.

This community proves patterns, builds guardrails, and makes collective expertise available to every member who needs it.

> [!NOTE]
> This release is in alpha. MCP server availability and skill scope may change as testing continues.

---

### What we share

This repo includes:

- **MCP servers** - first-party connectors that give AI tools access to Kaseya product data and actions for Datto RMM, Autotask PSA, and IT Glue
- **Skills** - pre-built, reusable skills for Claude that automate common MSP workflows
- **Setup instructions** - steps to connect MCP servers and install skills in Claude

---

### Who this is for

This repo is for:

- MSP technicians, engineers, automation engineers, and technical leads
- IT operations builders at internal IT departments
- Tool vendors building integrations (see Section 6A of the [Pre-Release Terms](GOVERNANCE/MCP-PRERELEASE-TERMS.md); offering an integration to more than one customer requires a Kaseya integration partner agreement)

---

### Community channels & support

| Channel | Details |
| --- | --- |
| Discord | For access, use the [Discord access form](https://forms.cloud.microsoft/r/gTPQAcDTeN). Do not post customer data, credentials or security issues in these channels. |
| Security issues | Report privately as described in [SECURITY.md](GOVERNANCE/SECURITY.md). Never post security issues in Discord or GitHub issues. |
| Community Calls | Every two weeks. See Discord for the schedule. |

---

## Table of Contents

1. [Getting Started](#getting-started)
2. [Supported Clients](#supported-clients)
3. [Supported Products and Tools](#supported-products-and-tools)
4. [Kaseya Tools & Skills](#kaseya-tools--skills)
5. [RMM Resources](RMM/)
6. [Autotask Resources](AUTOTASK/)
7. [IT Glue Resources](ITGLUE/)
8. [Disclaimer](GOVERNANCE/DISCLAIMERS.md#disclaimers-and-claim-waivers)
9. [Security](GOVERNANCE/SECURITY.md)
10. [Code of Conduct](GOVERNANCE/CODE_OF_CONDUCT.md)
11. [Governance Policy](GOVERNANCE/GOVERNANCE.md)
12. [Frequently asked questions](FREQUENTLY-ASKED-QUESTIONS.md)
13. [Kaseya MCP Servers Pre-Release Terms](GOVERNANCE/MCP-PRERELEASE-TERMS.md)

---

## Getting Started

> [!IMPORTANT]
> **By installing or using a Kaseya MCP server, extension, skill, or script from this repository, you agree to the [Kaseya MCP Servers Pre-Release Terms](GOVERNANCE/MCP-PRERELEASE-TERMS.md) on behalf of your organization.** If you do not agree, do not install or use them.

To get started, complete the following steps:

1. Browse the repo for tools, skills, and MCP servers relevant to your stack.
2. Review the prerequisites, and then follow the setup steps to connect your MCP servers and install skills in Claude.
3. Try something - break it, learn from it, and share what you found.

Have a question? See the [Frequently asked questions](FREQUENTLY-ASKED-QUESTIONS.md).

### Prerequisites

Before you begin, make sure you have:

- For Autotask and Datto RMM: an account with administrator access and API credentials generated for each product you want to connect.
- For IT Glue: Kaseya recommends OAuth 2.1 sign in, which needs no administrator access and no API credentials. If you use the API key method instead, you need an IT Glue account with administrator access and an API key. IT Glue also requires an Enterprise plan, whichever method you use.
- Claude Desktop, Claude Code, or another AI tool.

> [!NOTE]
> Our MCP servers have been officially certified for Claude Desktop and Claude Code so far.

If you connect IT Glue, you also need:

- An active IT Glue account on an Enterprise plan. The IT Glue MCP server and OAuth 2.1 sign in are not available on the Basic or Premium plans.
- Optional: The Autotask MCP server, to use ticket details in the IT Glue document skills.

### Setup: Connecting to MCP servers and skills

---

### Step 1: Generate credentials

Before connecting to MCP servers, generate application programming interface (API) credentials for Autotask and Datto RMM. IT Glue needs no API credentials when you sign in with OAuth 2.1; if you use the IT Glue API key method instead, generate an API key as well. **Have all values on hand before proceeding to Step 2.**

> [!CAUTION]
> When you **sign in to the IT Glue MCP server with your IT Glue account**, Claude works as you and follows your role and organization restrictions in IT Glue. An IT Glue API key, which is still available but not preferred, grants access to **all the information available in the API.**
>
> To read more about **RMM and Autotask's API permissions**, see the following documentation:
>
> - [Datto RMM API v2 documentation](https://rmm.datto.com/help/en/Content/2SETUP/APIv2.htm)
> - [Autotask: How accessing Autotask data as the MCP API User currently works](https://ww15.autotask.net/help/DeveloperHelp/Content/APIs/General/Define_API_User.htm)
> - [Autotask: Tailoring the MCP API User's Security Level: Creating or editing a custom security level](https://ww15.autotask.net/help/Content/4_Admin/1CompanySettings_Users/ResourcesUsersHR/Security/Create_Edit_Custom_Security_Level.htm?cshid=1139)

| Product | Values needed | How to generate credentials |
| --- | --- | --- |
| **Datto RMM** | Platform name and number, API Key, API Secret | [Generate API Key, Secret, and determine your platform number](GENERATING-API-KEYS.md#datto-rmm) |
| **IT Glue** | None. You sign in with your IT Glue account in Step 2 (Enterprise plan required). An API Key is still available but not preferred | [Sign in with your IT Glue account](#option-1-oauth-21-sign-in-it-glue-only---preferred), or [Generate API Key](GENERATING-API-KEYS.md#it-glue) |
| **Autotask** | Username, secret, Autotask MCP endpoint | [Generate username, secret, and determine your Autotask MCP endpoint](GENERATING-API-KEYS.md#autotask) |

> [!IMPORTANT]
> **Pre-release.** Kaseya MCP servers are pre-release (alpha, beta or early access) software provided under the [Kaseya MCP Servers Pre-Release Terms](GOVERNANCE/MCP-PRERELEASE-TERMS.md), together with your [Kaseya Master Agreement](https://www.kaseya.com/legal/kaseya-master-agreement/) and the [Kaseya Data Processing Addendum](https://www.kaseya.com/legal/kaseya-data-processing-addendum/). **By installing or using them, you agree to those terms.**
>
> **What a connected AI tool can do.** Depending on the product and the permissions of the credentials you use, your AI tool can:
>
> 1. **Read** the Content in your Kaseya product, exactly as it is stored. This may include usernames, passwords, client details, and other confidential data.
> 2. **Create and change** records (Autotask and IT Glue documents) and **permanently delete** ticket checklist items and ticket links (Autotask).
> 3. **Run automation components from your component library on your managed devices**, update device fields, and resolve alerts (Datto RMM). These actions preview by default and need confirmation.
>
> **Approvals are set in your AI tool.** Kaseya MCP servers cannot tell whether a person approved an action. Keep write tools on "Needs approval" in your AI tool. If you allow automatic approval, changes run without your review.
>
> Any action your AI tool takes with your credentials is your action. Review each proposed change before you approve it.
>
> **Prompt injection.** Text inside your data, such as a ticket note, a document, or a device name, can contain instructions that an AI tool may follow. Only approve actions you intended, and give each connection the narrowest access the product allows.
>
> **Credential scope.** What your AI tool can do is limited by the credentials you give it. Some products cannot limit API credentials to one person's permissions, and some API keys can read all data in an account. Check each product's API documentation, use the narrowest credentials available, and leave password access (for example, IT Glue **Password Access**) off unless you specifically need it. Do not share keys.
>
> **Who did what.** Changes are recorded under the API user or key whose credentials were used, not the person who asked the AI. If you need per-person records, give each technician their own API user or key.
>
> **Your AI provider.** The AI tool you connect (for example, Claude) is third-party technology governed by your agreement with its provider. It is not a Kaseya subprocessor. If you are an MSP, make sure your agreements with your clients allow you to send their data to that AI tool, and do not send health, criminal-justice, export-controlled, or payment-card data unless your AI provider's terms and the law permit it.
>
> **Certified environments.** Do not use these connectors for a government customer or in a regulated environment if that use requires FedRAMP, StateRAMP, TX-RAMP, CMMC, or another certification or authorization that Kaseya has not confirmed in writing.

---

### Step 2: Connect to MCP servers and install skills in Claude Desktop

### **Claude Desktop**

Choose where you use Claude, and then follow the matching option for each product you want to connect.

| Product | Claude Desktop | Claude Code (CLI) |
| --- | --- | --- |
| IT Glue | **OAuth 2.1 sign in (preferred)**, or MCPB bundle with API key | **OAuth 2.1 sign in (preferred)**, or setup script with API key |
| Autotask | MCPB bundle | Setup script |
| Datto RMM | MCPB bundle | Installer script |

> [!NOTE]
> OAuth 2.1 sign in is available only for IT Glue. It is not available yet for Autotask or Datto RMM, which connect with API credentials. For IT Glue, choose one method: you do not need both.

> [!IMPORTANT]
> The IT Glue MCP server, including OAuth 2.1 sign in, is available only to customers on an IT Glue Enterprise plan. IT Glue offers three plans (Basic, Premium, and Enterprise), and an Enterprise plan is required for both connection methods.

#### Option 1: OAuth 2.1 sign in (IT Glue only - preferred)

This is the preferred way to connect IT Glue. Use it instead of the IT Glue setup in Option 2 below, which uses an API key and is still available; you do not need both. Use the IT Glue MCP endpoint for your region:

| Region | Endpoint |
| --- | --- |
| NA | `https://mcp.itglue.com/mcp` |
| EU | `https://mcp.eu.itglue.com/mcp` |
| AU | `https://mcp.au.itglue.com/mcp` |

1. Download the IT Glue skills ZIP file, called itglue-plugin-0.2.0.zip, from the [IT Glue folder](ITGLUE).
   Installing these files means you agree to the [Kaseya MCP Servers Pre-Release Terms](GOVERNANCE/MCP-PRERELEASE-TERMS.md). Check each download against the SHA256SUMS file in its folder.
2. In Claude, open **Settings** and select **Customize** in the left sidebar.
3. At the top of the panel, click the **Connectors** tab.
4. Click **Add** in the upper-right corner and select **Add custom connector**. Enter a name such as _IT Glue_ and your region's endpoint as the URL, and then click **Add**.
5. Click **Connect**. Your browser opens the IT Glue sign in page.
6. Sign in to IT Glue: select your location, then log in with your username, password, and MFA. When prompted, authorize the connection.
7. Upload the skills ZIP file for IT Glue:
   1. In **Settings > Customize**, click the **Plugins** tab.
   2. Click **Add** in the upper-right corner.
   3. Select **Upload plugin**.
   4. Drag in, or browse to, the ZIP file you downloaded earlier.

_Having trouble signing in? See the [IT Glue FAQs](FREQUENTLY-ASKED-QUESTIONS.md#it-glue-faqs)._

_Continue on to Option 2 for Autotask and DRMM. The procedure above is only available for IT Glue._

**Option 2: MCPB Bundle in Claude Desktop**

1. Download the MCPB Bundle (MCPB) file and skills ZIP file listed for each product you want to connect.
   Installing these files means you agree to the [Kaseya MCP Servers Pre-Release Terms](GOVERNANCE/MCP-PRERELEASE-TERMS.md). Check each download against the SHA256SUMS file in its folder.

   | Product | Files | Link |
   | --- | --- | --- |
   | Autotask | autotask-0.4.1.mcpb, autotask-plugin-0.1.0.zip | [Autotask folder](AUTOTASK) |
   | Datto RMM | datto-rmm-0.1.0.mcpb, Datto-RMM-plugin-0.1.0.zip | [Datto RMM folder](RMM) |
   | IT Glue | itglue-0.1.3.mcpb, itglue-plugin-0.2.0.zip | [IT Glue folder](ITGLUE) |

2. Install the extension:
   1. In Claude, open **Settings** and select **Desktop app** in the left sidebar.
   2. Scroll to **Extensions** at the bottom and click **Manage**.
   3. Drag the MCPB file into the Extensions window.

      If you can't drag the file, click **Advanced settings**, click **Install extension**, select the MCPB file in the file explorer that opens, and then click **Install**.

3. Enter the credentials you generated in [Step 1](#step-1-generate-credentials) when prompted, and then click **Save**.

  > [!NOTE]
  > Claude Desktop shows extension settings and secrets values in its developer window once configured. Details [here](https://github.com/modelcontextprotocol/mcpb/issues/244).

4. Switch the extension's toggle from **Disabled** to **Enabled**, or turn it off and on if it was already enabled.

   _Optional: review the server's configuration._ Click **Configure** on the extension to see how the MCP server was set up, and then close the pop-up. To view the server's settings and tool permissions at any time, select **Customize** in the left sidebar and open the **Connectors** tab. Your server is listed there; click it to return to the Configure page.

5. Repeat steps 2 through 4 for each product you want to connect.
6. Upload the skills ZIP file for each product you connected:
   1. In **Settings > Customize**, click the **Plugins** tab.
   2. Click **Add** in the upper-right corner.
   3. Select **Upload plugin**.
   4. Drag in, or browse to, the ZIP file you downloaded earlier.
   5. Repeat these steps for each product.

_Having trouble connecting? See the [General FAQs](FREQUENTLY-ASKED-QUESTIONS.md#general-faqs), [Autotask FAQs](FREQUENTLY-ASKED-QUESTIONS.md#autotask-faqs), [Datto RMM FAQs](FREQUENTLY-ASKED-QUESTIONS.md#datto-rmm-faqs), or [IT Glue FAQs](FREQUENTLY-ASKED-QUESTIONS.md#it-glue-faqs)._

**Autotask on Linux (Claude Desktop, community-contributed)**

The Autotask MCPB bundle lists only Windows and macOS in its compatibility settings, so Claude Desktop on Linux won't let you install it. The Datto RMM and IT Glue bundles don't have this restriction. A community member tested the steps below on Ubuntu 26.04 and found that adding Linux to the bundle's compatibility list is enough, with no issues seen so far.

> [!NOTE]
> This is a community-contributed workaround, not an officially supported configuration. You are modifying the MCPB file locally, so the repacked file will not match the checksum in `SHA256SUMS`. Verify the original download against `SHA256SUMS` **before** you modify it. The [Pre-Release Terms](GOVERNANCE/MCP-PRERELEASE-TERMS.md) still apply.

_Prerequisites:_ `unzip`, `zip`, and `jq` installed, and the original `autotask-0.4.1.mcpb` downloaded from the [Autotask folder](AUTOTASK). Generate your Autotask credentials and MCP endpoint first (see [Step 1](GENERATING-API-KEYS.md#autotask)).

1. Create a working folder and unpack the bundle:
   ```bash
   mkdir autotask-mcpb
   cp autotask-0.4.1.mcpb autotask-mcpb/
   cd autotask-mcpb
   unzip autotask-0.4.1.mcpb
   ```
2. Add Linux to the platform list in `manifest.json`:
   ```bash
   jq '.compatibility.platforms = ((.compatibility.platforms // []) + ["linux"] | unique)' manifest.json > m.json && mv m.json manifest.json
   ```
3. Repack the bundle with `manifest.json` at the root of the zip, leaving out the `.mcpb` files:
   ```bash
   zip -r autotask-0.4.1-linux.mcpb . -x '*.mcpb'
   ```
4. In Claude Desktop, go to **Settings > Extensions**, and drag in `autotask-0.4.1-linux.mcpb`. If you can't drag the file, click **Advanced Settings**, click **Install Extension**, and select the file.
5. Enter your Autotask username, secret, and MCP endpoint (for example `https://mcp3.autotask.net/mcp`) when prompted, and then click **Save**.
6. Enable the extension, or turn it off and on if it was already on. Open **Configure** to confirm you can see the Autotask read and write tools.
7. Upload `autotask-plugin-0.1.0.zip` under **Plugins** to install the Autotask skills.


### **Claude Code (CLI)**

**Datto RMM**

_Prerequisite:_ Node.js 22 or newer and Claude Code (the `claude` command). Check with `node -v` and `claude --version`; only if either is missing or older, install [Node.js](https://nodejs.org) 22 or newer or Claude Code.

1. Download the [RMM folder](RMM) and keep `datto-rmm.mcpb`, `Datto-RMM-plugin.zip` and the installer script together in the same folder.
2. Run the installer for your system:
   - **macOS / Linux:** `sh install-claude-code.sh`
   - **Windows:** run `install-claude-code.cmd` (or `install-claude-code.ps1` from PowerShell)
3. When prompted, choose your platform number (1-7) from the [platform list in Step 1](#step-1-generate-credentials), then enter your Datto RMM API Key and API Secret.
4. The installer connects the `datto-rmm` MCP server to Claude Code (user scope) and installs the Datto RMM skills to `~/.claude/skills/datto-rmm`.
5. Start `claude` and ask: `List my Datto RMM sites.`

**Autotask**

1. Store your Autotask API credentials _(generated in [Step 1](GENERATING-API-KEYS.md#autotask))_, by running the `autotask-auth.ps1` script's `configure` verb from PowerShell:
   ```powershell
   powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\autotask-auth.ps1 configure
   ```
   `configure` does the following:
   - Prompts for the Autotask MCP endpoint _(found in the [Generating-API-Keys document](GENERATING-API-KEYS.md#autotask))_, which is the server's full URL, for example `https://mcp3.autotask.net/mcp`. The URL must start with `https://` and end with `/mcp`, or `configure` rejects it. Use the same URL in steps 2 and 3, in place of `<mcp-host>`.
   - Prompts for the Autotask API username, secret, and integration code. The secret and integration code are hidden as you type.
   - Stores the credentials encrypted for your Windows user only (DPAPI), in `%LOCALAPPDATA%\Kaseya\AutotaskMcp`.
2. Add the base HTTP entry:
   ```powershell
   claude mcp add --transport http --scope user autotask https://<mcp-host>/mcp
   ```
3. Open `%USERPROFILE%\.claude.json`, find the `"autotask"` entry in the top-level `"mcpServers"` object, and add `headersHelper`. Copy the `headersHelper` value from the entry that `configure` printed in step 1. The path in it is the absolute path to `autotask-auth.ps1` on this machine, with each backslash doubled for JSON. The entry has this shape:
   ```json
   "autotask": {
     "type": "http",
     "url": "https://<mcp-host>/mcp",
     "headersHelper": "powershell.exe -NoProfile -NonInteractive -ExecutionPolicy Bypass -File \"<path-to>\\autotask-auth.ps1\" headers -Profile default"
   }
   ```
4. Run `claude mcp get autotask`. The output shows the entry and its scope.

**IT Glue**

**Using OAuth 2.1:**

1. Add the IT Glue MCP server, replacing `<mcp-url>` with your region's endpoint:
   ```
   claude mcp add --transport http --scope user itglue <mcp-url>
   ```
2. Start `claude`, run `/mcp`, select **itglue**, and then select **Authenticate**. Your browser opens the IT Glue sign in page.
3. Sign in to IT Glue, and then approve the connection.
4. Ask: `List my IT Glue organizations.`

**Using MCPB**

_Prerequisite:_ Claude Code (the `claude` command) and the IT Glue API Key from [Step 1](GENERATING-API-KEYS.md#it-glue). Check with `claude --version`.

1. Store your IT Glue API key _(generated in [Step 1](GENERATING-API-KEYS.md#it-glue))_ by running the `itglue-auth.ps1` script's `configure` verb from PowerShell. Replace `NA` with `EU` or `AU` for those regions:
   ```powershell
   powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\itglue-auth.ps1 configure -Region NA
   ```
   `configure` does the following:
   - Prompts for the IT Glue API key. The key is hidden as you type, and `configure` rejects a value that does not start with `ITG.`.
   - Stores the key encrypted for your Windows user only (DPAPI), in `%LOCALAPPDATA%\Kaseya\ItGlueMcp`.
2. Choose the IT Glue MCP endpoint for your region. Use that URL in this step and in step 3, in place of `<mcp-url>`:

   | Region | Endpoint |
   | --- | --- |
   | NA | `https://mcp.itglue.com/mcp` |
   | EU | `https://mcp.eu.itglue.com/mcp` |
   | AU | `https://mcp.au.itglue.com/mcp` |

   Add the base HTTP entry:

   ```powershell
   claude mcp add --transport http --scope user itglue <mcp-url>
   ```

3. Open `%USERPROFILE%\.claude.json`, find the `"itglue"` entry in the top-level `"mcpServers"` object, and add `headersHelper`. The path in it is the absolute path to `itglue-auth.ps1` on this machine, with each backslash doubled for JSON. Use the same region in `-Region` as in the URL: `NA`, `EU`, or `AU`. The entry has this shape:
   ```json
   "itglue": {
     "type": "http",
     "url": "<mcp-url>",
     "headersHelper": "powershell.exe -NoProfile -NonInteractive -ExecutionPolicy Bypass -File \"<path-to>\\itglue-auth.ps1\" headers -Region NA"
   }
   ```
   The helper prints the `x-api-key` and `MCP-Protocol-Version` headers when Claude Code connects, so the entry holds no key.
4. Run `claude mcp get itglue`. The output shows the entry and its scope.
5. Start `claude` and ask: `List my IT Glue organizations.`

> [!NOTE]
> `itglue-auth.ps1` needs Windows PowerShell 5.1, which every supported Windows version includes. It does not work on macOS or Linux.

---

## Supported clients

| Client | Supported |
| --- | --- |
| Claude Desktop | Yes |
| Claude Code (CLI) | Yes |

---

## Supported products and tools

| Product | What skills can do |
| --- | --- |
| **Datto RMM** | Run components and scripts, triage alerts, check device health, and audit hardware |
| **IT Glue** (requires an Enterprise plan) | Build site-visit packs, score a client’s documentation, review documentation and asset health, and find, update, and create documents from a ticket |
| **Autotask** | Read and update tickets, post notes, and provide ticket briefings |

---

## Kaseya tools & skills

Skills in the Kaseya community come in two levels of complexity, and they work together.

- **Tools** do one specific thing — read a ticket, check whether a device is online, post a note, or run a script. Tools are simple, fast, and useful on their own.

- **Skills** are complete workflows. They string tools together in the right order to handle an entire process from first look to final documentation, and you approve the key steps along the way.

Run any tool or skill on its own, outside of a workflow, whenever you need it.

Follow this approach as you explore tools and skills with MCP servers:

1. Start with simple query tools (read).
2. Move to simple update tools (write, with guardrails).
3. Progress to simple skills as workflows.

## Kaseya MCP tools

### Autotask

| Tool | Operation | Description |
| --- | --- | --- |
| **search-entities** | Read | Find the Autotask entity name that matches a plain-language description. |
| **describe-entity** | Read | Return the live field schema: field names, data types, flags, picklist values, and supported operators. |
| **query-entity** | Read | Query an entity with filters, one `anyOf` group, fields, and a limit. Return rows in identifier (ID) order, with a `nextPage` hint. |
| **count-entities** | Read | Count rows that match the filters, without fetching them. |
| **get-entity** | Read | Get one row by numeric ID. Return `found: false` if no row has that ID. |
| **search-tickets** | Read | Search tickets by company, status, title, assignment, and date. No query DSL needed. Default to open tickets. |
| **get-ticket** | Read | Get one ticket by ID, with full detail in ticket vocabulary. |
| **create-entity** | Write | Create a row, read it back, and return it enriched. Do not resend the create request to check whether it worked. |
| **update-entity** | Write | Update one row by ID, read it back, and return it enriched. |
| **delete-entity** | Write | Permanently delete one row. Only working rows and link rows accept a delete — business records never do. |
| **add-ticket-note** | Write | Add a note to an existing ticket. Return the note, read back and enriched. |

See [Autotask Documentation](AUTOTASK/Autotask-Skills-documentation.md#entities) to see which entities are included in MCP servers.

### Datto RMM

| Tool | Operation | Description |
| --- | --- | --- |
| **list_sites** | Read | Retrieve a paginated list of sites in the authenticated Datto RMM tenant. |
| **get_site** | Read | Retrieve detailed information about a specific site. |
| **list_devices** | Read | List and search managed devices, with optional site, device filter, hostname, device ID, or MAC address filtering. |
| **get_device** | Read | Retrieve detailed information about a specific managed device. |
| **get_device_audit** | Read | Retrieve hardware, storage, network, and operating-system audit information for a device. |
| **list_device_software** | Read | Retrieve a paginated list of audited software installed on a device. |
| **list_patches** | Read | Retrieve patch information for a device or site, including installation and approval status. |
| **list_activity_logs** | Read | Retrieve activity history scoped by device, device filter, or account, with time-range filtering and cursor pagination. |
| **list_device_filters** | Read | Retrieve available default, custom, or site-specific device filters. |
| **update_device_udfs** | Write | Update selected device user-defined fields without modifying omitted fields. Preview changes by default; require explicit confirmation to apply them. |
| **list_components** | Read | Retrieve a paginated catalog of automation components available for execution. |
| **create_job** | Write / Execute | Execute an automation component on a device and return the created job UID. Preview execution by default; require explicit confirmation to submit the job. |
| **get_job_status** | Read | Retrieve job status, device-specific execution results, and available standard output and error output. |
| **list_alerts** | Read | Retrieve paginated open or resolved monitoring alerts for a device, site, or account. |
| **get_alert** | Read | Retrieve details of a specific monitoring alert. |
| **resolve_alert** | Write | Resolve a monitoring alert. Previews the action by default; requires explicit confirmation and leaves already-resolved alerts unchanged. |

### IT Glue

The IT Glue MCP server requires an IT Glue Enterprise plan.

| Tool | Operation | Description |
| --- | --- | --- |
| **list_organizations** | Read | List organizations with optional filtering, exclusion, range filtering, sorting, and related-resource includes. |
| **search_organizations** (experimental) | Read | Find organizations by name and get their organization ID. Returns best matches first, limited to the top results. |
| **get_organization** | Read | Retrieve a specific organization by ID, with optional related resources. |
| **list_configurations** | Read | List configurations, filterable by ID, name, serial number, MAC address, asset tag, archived state, and PSA/RMM IDs, with sorting and includes. |
| **get_configuration** | Read | Retrieve full details of a configuration by ID, with optional sideloaded relationships. |
| **list_documents** | Read | List document metadata (no content) in an organization, optionally filtered by folder. |
| **search_documents** (experimental) | Read | Search document names or content in one organization across all folders. Returns best matches first. To search content, turn on AI Search; see the note below for details. |
| **get_document** | Read | Retrieve a complete document by ID, including metadata and all sections. |
| **list_document_folders** | Read | List an organization's document folders: all, root-level only, or the direct children of a folder. |
| **create_document** | Write | Create a document in an organization, optionally with sections. It is created unpublished, and this tool cannot publish it. |
| **update_document** | Write | Rename an existing document. Its sections, folder, and permissions are not changed. |
| **update_document_sections** | Write | Add or change sections of an existing document: content, heading level, step settings, or position. Saved as a draft; this tool cannot publish. |
| **list_locations** | Read | List locations, filterable by ID, organization, name, city, region, country, and PSA ID, with sorting. |
| **get_location** | Read | Retrieve a location by ID, including its notes, with optional related resources. |
| **list_flexible_assets** | Read | List the flexible assets of one flexible asset type, filterable by organization, name, ID, and archived state. |
| **get_flexible_asset** | Read | Retrieve a flexible asset by ID, including its field values, with optional related resources. |
| **list_flexible_asset_types** | Read | List flexible asset types (sets of custom fields, such as LAN or Backup), filterable by name, icon, and enabled state. |
| **get_flexible_asset_type** | Read | Retrieve a flexible asset type by ID, optionally with its fields. |
| **list_flexible_asset_fields** | Read | List the fields of a flexible asset type, in order. |
| **get_flexible_asset_field** | Read | Retrieve a flexible asset field by ID. |

> [!NOTE]
> - Documents, locations, flexible assets, and flexible asset types can be searched by names only. To search documents by context, including document body content and related items, enable Kaseya Assist and AI Search in your IT Glue account. Navigate to **Admin > AI**, turn on **Enable Kaseya Assist**, and verify that **AI Search** is also enabled.
> - IT Glue now records MCP activity in the Activity Logs. Each entry identifies the user and labels the action, such as "Document created by MCP" or "Location viewed by MCP".

## Skills

The following skills for Claude Desktop automate Datto RMM, Autotask, and IT Glue workflows, with no coding required. This guide walks through each skill and what to expect when you use it, so your team can start saving time immediately.

| Product | Skill | What it automates |
| --- | --- | --- |
| Autotask | [autotask-briefing](AUTOTASK/Autotask-Skills-documentation.md#autotask-briefing) | Assembles a complete briefing on one Autotask record and everything attached to it. Use this skill to understand, summarise, or get context on a ticket, company, contact, or device. |
| Autotask | [autotask-guarded-changes](AUTOTASK/Autotask-Skills-documentation.md#autotask-guarded-changes) | Controls every change to Autotask data. Reads the record first, proposes the change for you to confirm, then sends each write once, and reports what Autotask holds afterward. |
| Datto RMM | [drmm-morning-pulse](RMM/DRMM-Skills-documentation.md#morning-pulse) | Reads devices, open alerts, overnight resolved alerts, and the overnight activity log; separates new overnight drops from long-dead gear, spots servers about to fail, and gives you a plan ranked by customer impact. |
| Datto RMM | [drmm-device-quick-look](RMM/DRMM-Skills-documentation.md#device-quick-look) | Finds the device by hostname, part of a name, MAC address or ID; reads its record, hardware, alerts, patches, software, and recent activity; trends disk space and groups repeating alerts. |
| Datto RMM | [drmm-patch-posture](RMM/DRMM-Skills-documentation.md#patch-posture) | Reads patch status across servers and workstations, names failing and pending updates, and flags conditions that will break the next patch cycle (such as disk full or servicing errors). |
| Datto RMM | [drmm-stale-and-ghost-devices](RMM/DRMM-Skills-documentation.md#stale-and-ghost-devices) | Finds long-offline devices, ghosts (re-imaged or renamed machines left behind, duplicate enrollments), suspended agents, and sites holding only dead records, with an estimate of the seats involved. |
| Datto RMM | [drmm-security-coverage-gaps](RMM/DRMM-Skills-documentation.md#security-coverage-gaps) | Vendor-neutral: checks antivirus presence, running state and updates; finds EDR and MDR agents through device filters; and flags conflicting products. Provides per-site figures you can hand to a customer or an insurance questionnaire. |
| Datto RMM | [drmm-device-timeline](RMM/DRMM-Skills-documentation.md#device-timeline) | Builds one timeline from the activity log (jobs, patches, remote sessions, changes) and alerts, marks what happened just before the problem, and states timing, never blame. Suggests which Windows event log entries you should check. |
| Datto RMM | [drmm-alert-noise-review](RMM/DRMM-Skills-documentation.md#alert-noise-review) | Groups recent alerts by type and device, scores the noise (self-resolving, flapping, same time every day, tickets nobody needed, alerts on dead gear), and recommends a specific tuning step — while protecting alerts that are noisy but real. |
| Datto RMM | [drmm-software-finder](RMM/DRMM-Skills-documentation.md#software-finder) | Groups devices by version and site, rates versions current, behind, or end of life against the vendor's latest release, and can look for shadow IT (remote-control tools, personal VPNs, P2P, other RMMs) or a whole category of software. |
| Datto RMM | [drmm-os-lifecycle](RMM/DRMM-Skills-documentation.md#os-lifecycle) | Checks every device's OS and build against live end-of-life dates for Windows, Windows Server, macOS, common Linux distributions, and ESXi; marks paid extended updates where possible; prioritizes servers first. |
| IT Glue | [itglue-organization-overview](ITGLUE/ITGlue-Skills-documentation.md#itglue-organization-overview) | Builds a one-page site pack of network gear, internet details, printers, site documents, and ticket hints, with gaps flagged. |
| IT Glue | [itglue-hygiene-check](ITGLUE/ITGlue-Skills-documentation.md#itglue-hygiene-check) | Creates a scorecard of one client's documentation quality plus what to fix first. |
| IT Glue | [itglue-environment-review](ITGLUE/ITGlue-Skills-documentation.md#itglue-environment-review) | Produces a Documentation and Asset Health Review report for one client. Contains the following: summary, environment at a glance, lifecycle, security documentation, document health, data quality, recommended actions, and what is not covered. |
| IT Glue | [itglue-ticket-documentation-finder](ITGLUE/ITGlue-Skills-documentation.md#itglue-ticket-documentation-finder) | Finds the IT Glue documents most relevant to an Autotask ticket, reads them in full, and explains why each one applies. |
| IT Glue | [itglue-update-docs-from-ticket](ITGLUE/ITGlue-Skills-documentation.md#itglue-update-docs-from-ticket) | Proposes edits to existing documents from what changed in a ticket, and saves them as a draft after you approve. |
| IT Glue | [itglue-create-docs-from-ticket](ITGLUE/ITGlue-Skills-documentation.md#itglue-create-docs-from-ticket) | Drafts a new document from the work done in a ticket, and creates it unpublished after you approve. |

## FAQs

Find answers to common questions in the [Frequently asked questions](FREQUENTLY-ASKED-QUESTIONS.md) page, or go straight to the FAQs you need:

- [General FAQs](FREQUENTLY-ASKED-QUESTIONS.md#general-faqs)
- [Autotask FAQs](FREQUENTLY-ASKED-QUESTIONS.md#autotask-faqs)
- [Datto RMM FAQs](FREQUENTLY-ASKED-QUESTIONS.md#datto-rmm-faqs)
- [IT Glue FAQs](FREQUENTLY-ASKED-QUESTIONS.md#it-glue-faqs)

## Legal documents

This repository is part of the Kaseya Insights Community, a forum for practitioners using Kaseya's AI capabilities. The Community is not a Kaseya product. The Community documents below govern participation in the Community. Your use of the Kaseya MCP servers is governed by the Kaseya MCP Servers Pre-Release Terms and your Kaseya agreement. Tool vendors and integration developers working with Kaseya customers are covered by Section 6A of the [Pre-Release Terms](GOVERNANCE/MCP-PRERELEASE-TERMS.md); to offer an integration to more than one customer, you also need a Kaseya integration partner agreement (Kaseya TAP or the Autotask Integration Hub).

| Document | Purpose |
| --- | --- |
| [Kaseya MCP Servers Pre-Release Terms](GOVERNANCE/MCP-PRERELEASE-TERMS.md) | Terms that govern your use of the Kaseya MCP servers, extensions, skills and scripts. |
| [License](LICENSE.md) | License for the documentation and skills in this repository. Extension bundles and hosted services are proprietary; see the Pre-Release Terms. |
| [Security Policy](GOVERNANCE/SECURITY.md) | How to report security vulnerabilities privately. |
| [Code of Conduct](GOVERNANCE/CODE_OF_CONDUCT.md) | Standards for Community channels. |
| [Governance Policy](GOVERNANCE/GOVERNANCE.md) | Community roles. |
| [Disclaimers](GOVERNANCE/DISCLAIMERS.md) | Disclaimers for Community contributions and Community channels. They do not apply to Kaseya products or services, including Kaseya Insights and the Kaseya MCP servers. |
