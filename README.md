# CMF Portal

An internal **ASP.NET Web Forms (.NET Framework 4.8)** web portal for Intel CMF (Customer Must-Fix) tracking, platform dashboards, sighting triage, AI-assisted analysis, and executive reporting.

---

## Where to Find Things (Quick Lookup)

Use this table to jump straight to the right file for common questions or edits:

| What you want to check or change | File(s) to open |
|---|---|
| **AI Debug Summary** — prompt instructions, validation & retrieval spec | `docs/ai-skills/Dbg_sum_Skill.md` (spec) · `App_Code/AiSummaryService.cs` (prompt/validation) · `App_Code/HsdPortalService.cs` (comment & forum extraction) |
| **AI Issue Details** — prompt instructions & Q&A spec | `docs/ai-skills/Issue_Details_Skill.md` (spec) · `App_Code/AiSummaryService.cs` (prompt/formatting) |
| **AI CMF Analysis** — Story Brief, 7-Point SQA & recommendation spec | `docs/ai-skills/CMF_Analysis_Skill.md` (spec) · `App_Code/CmfRecommendationService.cs` (scoring/SQA) · `App_Code/AiSummaryService.cs` (Story Brief) |
| **Scoring rubrics, weights, thresholds & disposition table** | `App_Data/cmf-assistant-config.json` (`scoringRules`) — also editable via the **Config / CMF Rules** admin tab |
| **HSDES API retrieval, comment parsing & authentication** | `App_Code/HsdPortalService.cs` · `App_Data/cmf-assistant-config.json` (`hsd`) |
| **AI models, endpoints & API keys** | `Web.config` (`GNAI:ApiKey`, `GNAI:Proxy`, `HSD:ApiToken`) · `App_Data/cmf-assistant-config.json` (`gnai`) · `App_Data/dashboard-ai-config.json` (Dashboard AI model override) |
| **Dashboard AI Insights** — briefing & review logic | `App_Code/CmfPlatformBriefingService.cs` · `App_Code/CmfDashboardInsightsService.cs` · `Scripts/cmf-dashboard-insights.js` |
| **Ask CMF Pulse** — General Query, Trend Graph & PPT export | `App_Code/CmfGlobalAssistantService.cs` · `App_Code/CmfGeneralQueryService.cs` · `App_Code/CmfSummaryTrendService.cs` · `App_Code/CmfRequestIntentService.cs` · `App_Code/CmfExecutivePptxService.cs` |
| **PowerPoint template & download handler** | `App_Data/ask-cmf-pulse/ppt-template/README.md` · `CmfPptxDownload.ashx` · `App_Code/CmfPptxDownloadHandler.cs` |
| **Platform discovery & processor mapping** | `App_Code/CmfPlatformCatalog.cs` |
| **Dashboard date filtering** | `App_Code/CmfDashboardDateFilter.cs` |
| **Reviewer feedback memory** | `App_Code/CmfFeedbackMemoryService.cs` · `App_Data/cmf-assistant-config.json` (`plugins.feedbackMemory`) |
| **Main UI, layout & WebMethods** | `CMF_Web_portal.aspx` · `CMF_Web_portal.aspx.cs` · `Scripts/cmf-portal-main.js` · `Content/cmf-portal-theme.css` |
| **AI response cache & error diagnostics** | `App_Data/cmf-assistant-cache/` · `App_Code/CmfAssistantResponseCache.cs` |

---

## Key Features

| Feature / Tab | What It Does |
|---|---|
| **Dashboard** *(Overall & Platform)* | Dynamic platform discovery, summary KPIs with 7-day trend indicators, week-end backlog & weekly flow charts, OEM/design/milestone tables, heatmap, and a shared `date_cmf_decided` date filter. |
| **Dashboard AI Insights** | Evidence-grounded, independently verified briefing cards (`Highlights`, `Lowlights`, `Recommended Focus Areas`, and platform-level `Customer Issues`) with expandable source citations. |
| **Issue List** | Filterable, paginated sighting grid with customizable columns, inline editing (S.No column), Excel (`.xlsx`) export, **AI Issue Details** drawer (brief + follow-up Q&A), and **AI Debug Summary** modal (1–2 sentence summary + 5-day staleness note). |
| **CMF Pending List & CMF Analysis** | Active assessment queue with KPI cards, filters, and the **CMF Analysis** drawer: 3-part Story Brief, 7-Point SQA completeness gate, weighted recommendation (`CMF_OK`, `CMF_REVIEW`, `CMF_REJECT`, `CMF_INCOMPLETE`, `CMF_DUPLICATE`), feedback memory, and Q&A. |
| **Ask CMF Pulse** | Cross-tab assistant supporting **General Query** (text/tables + live HSD lookup), **Trend Graph** (12 chart types, PNG & editable PPTX export), and **PPT Generation** (multi-platform/ingredient native `.pptx` decks). |
| **Config / CMF Rules** *(Admin Mode)* | Admin UI to update scoring rubrics, weights, thresholds, guardrails, and jargon mappings in `App_Data/cmf-assistant-config.json`. |

> **Removed Feature — Reports & Analytics:** The legacy **Reports & Analytics** tab (including `App_Code/ReportsAssistantService.cs`, `Scripts/analytics_chatbot.py`, and `App_Data/reports-assistant/templates/`) has been removed as unused. No portal feature requires Python. *(Note: `App_Data/reports-assistant/pulse-templates.json` is retained because it is actively used by **Ask CMF Pulse**.)*

---

## Tech Stack

- **Backend:** C# / ASP.NET Web Forms on **.NET Framework 4.8** (Windows + IIS / IIS Express)
- **Database:** Microsoft SQL Server (`System.Data.SqlClient`, `gfxitt` connection string)
- **Frontend:** HTML, CSS, JavaScript, PptxGenJS 4.0.1 (client-side PPTX chart export)
- **AI & Integrations:** GNAI (`claude-sonnet-5-5`, Anthropic Messages API), Live HSDES REST API (`hsdes-api.intel.com`), `EPPlus.dll` / `DocumentFormat.OpenXml.dll`

---

## Project Structure

```text
cmf_portal/
├── CMF_Web_portal.aspx                 # Main Web Forms UI & client logic
├── CMF_Web_portal.aspx.cs              # Code-behind & ASP.NET WebMethods
├── CmfPptxDownload.ashx                # PowerPoint download handler
├── Web.config                          # SQL, GNAI/HSD credentials, .NET 4.8 & IIS settings
├── App_Code/                           # Server-side C# services
├── App_Data/
│   ├── cmf-assistant-config.json       # Models, HSD settings, scoring rules & plugins
│   ├── dashboard-ai-config.json        # Dashboard AI Insights model override
│   ├── ask-cmf-pulse/ppt-template/     # PPTX template assets & README
│   ├── cmf-assistant-cache/            # Runtime AI cache & error diagnostics
│   ├── cmf-pending-history/            # Pending history state
│   └── reports-assistant/              # Ask CMF Pulse template config (pulse-templates.json)
├── Content/                            # CSS themes & IBM Plex Sans font
├── Scripts/                            # Runtime JS modules, PptxGenJS & helper scripts
├── bin/                                # Runtime DLLs (EPPlus, OpenXml, etc.)
└── docs/ai-skills/                     # Detailed AI feature specifications
    ├── CMF_Analysis_Skill.md
    ├── Dbg_sum_Skill.md
    └── Issue_Details_Skill.md
```

---

## Prerequisites

- **Windows** with **.NET Framework 4.8** (built into Windows 10 1903+, Windows 11, and Windows Server 2022+)
- **IIS Express** (local development) or **IIS** (production)
- Network access to:
  - SQL Server (`gfxitt`)
  - GNAI (`https://gnai.intel.com/...`)
  - HSDES REST API (`https://hsdes-api.intel.com/rest/article`)
- *(Optional)* Corporate Active Directory access (`System.DirectoryServices.AccountManagement`) for owner display name resolution

---

## Configuration

Configuration lives in three files. **Never commit real API keys, tokens, or connection strings.**

### 1. `Web.config` (Infrastructure & Credentials)

| Setting | Purpose |
|---|---|
| `connectionStrings` → `gfxitt` | SQL Server connection string (`System.Data.SqlClient`). |
| `Database:ConnectionName` | Connection string name (default: `gfxitt`). |
| `GNAI:ApiKey` | Shared API key used by all GNAI-backed features. |
| `GNAI:Proxy` | Corporate proxy URL if required (e.g., `http://proxy-iind.intel.com:911`). |
| `GNAI:RequestTimeoutSeconds` | Timeout for AI requests. |
| `AI:InsightsRequestTimeoutSeconds` | Optional per-request timeout for Dashboard AI Insights (`15`–`300`, default `120`). |
| `HSD:ApiToken` *(or `HSD:Authorization`)* | **Recommended for IIS production:** bearer token for a service account with HSDES read access. When omitted, calls fall back to the Windows process identity (Kerberos/SSPI). |
| `HSD:UseDefaultCredentials` | Controls default Windows credentials when no `HSD:ApiToken` is set. |

### 2. `App_Data/cmf-assistant-config.json` (Features & Rules)
- **`gnai`**: Endpoint URLs, `primaryModel`, `fastSummaryModel`, and `fallbackModels`.
- **`hsd`**: `enabled`, `providerOrder` (`["rest"]`), `articleApiBaseUrl`, `timeoutSeconds`, and `cacheRefreshSeconds`.
- **`scoringRules`**: Weighted formula, thresholds, mandatory requirements, dimension rubrics, and disposition table.
- **`plugins.feedbackMemory`**: Storage path and few-shot example limit for reviewer feedback.

### 3. `App_Data/dashboard-ai-config.json` (Dashboard AI Model Override)
Controls which GNAI model/endpoint **Dashboard AI Insights** uses. Changes apply on the next request without restarting IIS.

---

## Run Locally (IIS Express)

```powershell
& "C:\Program Files\IIS Express\iisexpress.exe" /path:"C:\Path\To\cmf_portal" /port:8080
```

Open `http://localhost:8080/CMF_Web_portal.aspx` (or `http://localhost:8080/`).

### Quick Health Check
```powershell
curl.exe -I http://localhost:8080/CMF_Web_portal.aspx
# Expect: HTTP/1.1 200 OK
```

### If Port 8080 Is Already In Use
```powershell
netstat -ano | findstr :8080
taskkill /F /IM iisexpress.exe
# Or start on a different port:
& "C:\Program Files\IIS Express\iisexpress.exe" /path:"C:\Path\To\cmf_portal" /port:8081
```

---

## Production Deployment (Windows Server + IIS)

1. **Copy runtime files directly into the IIS site root (`wwwroot`)** — do not create a subfolder:
   - **Copy:** `CMF_Web_portal.aspx`, `CMF_Web_portal.aspx.cs`, `CmfPptxDownload.ashx`, `Web.config`, `App_Code/`, `App_Data/` *(with local cache files cleared)*, `bin/`, `Content/`, `Scripts/`, `docs/` *(optional)*.
   - **Exclude:** `.git/`, `.gitignore`, `Start_CMF_Portal.bat`, `README.md`, `guide.md`, `Scripts/tests/`, `Scripts/Extract-CmfPulsePptxTemplate.ps1`, and local artifacts (`others/`, `page*.html`).
   - **Keep:** `aspnet_client/` (managed by IIS).
2. **Verify IIS settings:**
   - Application Pool: `.NET CLR Version = v4.0`, **Integrated** pipeline mode.
   - Authentication: **Windows Authentication = Enabled**, Anonymous = Disabled.
   - Default Document: `CMF_Web_portal.aspx`.
   - Set `<compilation debug="false" targetFramework="4.8">` in `Web.config`.
3. **Grant Modify (Read/Write) permissions** for the IIS App Pool identity on `App_Data/`.
4. **Configure HSDES read access for the server:**
   - Either grant the IIS App Pool / service account read access to the required HSDES records, **or** set `HSD:ApiToken` in `Web.config`.
5. **Load-balanced setups:**
   - Use SQL Server Session State (if sticky sessions are disabled), a static `<machineKey>` in `Web.config`, and DFSR/shared replication for `App_Data/` across nodes.

---

## Validation

### Pre-Compile Check
```powershell
& "$env:WINDIR\Microsoft.NET\Framework64\v4.0.30319\aspnet_compiler.exe" -v / -p "$PWD" -x /others -nologo
```

### Automated Tests *(when `Scripts/tests/` is present in your repo)*
```powershell
node --test .\Scripts\tests\issue-list-features.test.js `
            .\Scripts\tests\issue-list-presentation.test.js `
            .\Scripts\tests\portal-integration.test.js `
            .\Scripts\tests\debug-summary.test.js
```

---

## Troubleshooting

| Symptom | What to Check |
|---|---|
| **`HTTP 500` on first load** | Capture details via `curl.exe -s http://localhost:8080/CMF_Web_portal.aspx > page500.html` and search for `Parser Error Message`, `Compiler Error Message`, or `CS[0-9]{4}`. Check `bin/` DLLs and `Web.config`. |
| **Database connection fails** | Verify `gfxitt` in `Web.config`, SQL Server access from the host, and that platform tables exist. |
| **HSD HTTP 400 (`User does not have read access`)** | The production IIS App Pool / service account lacks read permission on that sighting. Grant HSDES read access to the service account or configure `HSD:ApiToken` in `Web.config`. |
| **HSD HTTP 401 / timeout** | Check Kerberos ticket (`klist`), `HSD:ApiToken`, `hsd.timeoutSeconds`, and network access to `hsdes-api.intel.com`. |
| **AI buttons fail or time out** | Verify `GNAI:ApiKey`, `GNAI:Proxy`, `gnai.endpoint` / `gnai.primaryModel`, and `GNAI:RequestTimeoutSeconds`. |

---

## Local / Generated Artifacts (Do Not Commit)

- `page*.html`, `rendered*.html`, `portal-after-*.html`
- `App_Data/cmf-assistant-cache/*`
- `App_Data/reports-assistant/*.csv`
- `Content/generated-reports/*`
- `others/` (archived local test pages)
