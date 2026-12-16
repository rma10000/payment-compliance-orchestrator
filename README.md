# Payment Compliance Orchestrator

[![CI](https://github.com/rma10000/payment-compliance-orchestrator/actions/workflows/ci.yml/badge.svg)](https://github.com/rma10000/payment-compliance-orchestrator/actions/workflows/ci.yml)

A UK payment compliance and human sign-off tool built with C# (.NET 10), ASP.NET Core, Microsoft Semantic Kernel, Groq, and React (TypeScript) that checks OFSI watchlists, catches split transfers over the £10,000 UK limit, blocks unauthorised overrides (HTTP 403), and drafts UK NCA Suspicious Activity Reports (£0 runtime cost)

---

## Why I Built This

Checking every bank transfer by hand slows down payment operations, while letting software auto-approve risky payments or miscalculate fees breaks UK Money Laundering Regulations fast

This console turns payment screening and sign-off into a controlled, step-by-step workflow:
* Hard C# rules come first: Fee maths (1.5% plus a £25 high-risk country fee), OFSI watchlist checks, and rolling 24-hour £10,000 split-transfer limits run in strict C# decimal code rather than text model guesses
* Role-gated human sign-off: Low-risk payments clear automatically, while flagged transfers pause in a review queue where an OPS_ANALYST is blocked (HTTP 403) from overriding SENIOR_MLRO approval.
* Audit and compliance ready: In FCA-regulated FinTech and banking teams, flagged payments need a clear paper trail. When a Senior MLRO rejects a transfer, Semantic Kernel drafts a UK NCA Suspicious Activity Report (SAR) ready for review

---

## Before and After 

#### Before 
* A customer sends three £4,200 transfers within 24 hours (£12,600 total) or sends £3,000 to a high-risk country (MM) matching a watchlist name (Victor Boute). Basic single-payment checks miss the split transfers, or a junior analyst clears a risky payment without MLRO sign-off
#### After 
* Auto-Cleared Transfer: A £450 domestic transfer (GB) calculates an exact £6.75 fee (1.5%) and clears straight away (APPROVED)
* Blocked Split Transfers: Three £4,200 transfers within 24 hours auto-approve the first two (£4.2k, £8.4k), then stop the third (£12.6k) at the £10,000 UK MLR limit (PENDING_REVIEW)
* Role-Gated Watchlist Block: A £3,000 transfer to MM matching Victor Boute scores 100/100 risk with a £70.00 fee, blocks an OPS_ANALYST override (HTTP 403), and writes a UK NCA SAR draft once a SENIOR_MLRO rejects it

---
## System Design

<img width="846" height="160" alt="image" src="https://github.com/user-attachments/assets/7c642a89-0b9f-4529-a6bf-7a34fce92e1e" />


---

## First Time Setup and Launch

Build the React UI into wwwroot/ and start the .NET 10 server. Add a free GROQ_API_KEY from Groq to .env to run live SAR report generation

### Prerequisites
* [.NET 10 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)
* [Node.js 20+](https://nodejs.org)
* Free [Groq API Key](https://api.groq.com/openai/v1) saved in a root `.env` file (`GROQ_API_KEY=your_key`)


### macOS / Linux (Bash or Zsh)

```bash
git clone https://github.com/rma10000/payment-compliance-orchestrator
cd payment-compliance-orchestrator
cp .env.example .env       # Add your Groq API key (GROQ_API_KEY)
npm install && npm run build
mkdir -p wwwroot && cp -r dist/* wwwroot/
dotnet run --project kernal_compliance.csproj --urls "http://localhost:5000"
```

Open **`http://localhost:5000`** in your browser (or VS Code `Simple Browser: Show`) to use the interactive console


### Windows (PowerShell 5.1+)
```powershell
git clone https://github.com/rma10000/payment-compliance-orchestrator.git; cd payment-compliance-orchestrator
Copy-Item .env.example .env
npm install; npm run build
New-Item -ItemType Directory -Force -Path "wwwroot" | Out-Null
Copy-Item -Path "dist\*" -Destination "wwwroot" -Recurse -Force
dotnet run --project kernal_compliance.csproj --urls "http://localhost:5000"
```
Open **`http://localhost:5000`** in your browser to use the compliance console


### Rerunning Later
You only need to install npm packages and build wwwroot/ once. Next time, start the API server directly

### macOS / Linux (Bash or Zsh)
```
dotnet run --project kernal_compliance.csproj --urls "http://localhost:5000"
```

### Windows (PowerShell 5.1+)
```
dotnet run --project kernal_compliance.csproj --urls "http://localhost:5000"
```

---

## How It Works

Incoming payment checks run through a step-by-step C# and Semantic Kernel pipeline:
1. Sanctions and Country Check: Matches sender and recipient names against OFSI watchlist entries and flags high-risk countries (MM, etc.).
2. Fee and Split-Transfer Maths: Uses C# decimal to calculate the 1.5% base fee plus any £25 high-risk surcharge, and checks rolling 24-hour sender totals against the £10,000 UK MLR limit.
3. Auto-Clear Gate: Low-risk payments below thresholds clear right away (APPROVED) without waiting on the text model; flagged payments wait in PENDING_REVIEW.
4. Role-Gated Sign-Off (HTTP 403): Checks caller roles on POST /api/cases/{id}/decide so OPS_ANALYST users cannot approve high-risk cases meant for a SENIOR_MLRO.
5. NCA SAR Draft (Semantic Kernel + Groq): Calls Semantic Kernel only when a Senior MLRO rejects a flagged payment, generating a UK National Crime Agency SAR draft for review.


---

## Test Results

```
$s = Start-Job { dotnet run --project "$PWD\kernal_compliance.csproj" --urls "http://localhost:5000" }; Start-Sleep 4; dotnet test complianceApi.Tests.csproj; Stop-Job $s; Remove-Job $s
```

Verified via `dotnet test` (`xUnit` integration suite against `http://localhost:5000`):

```text
[xUnit.net 00:00:00.00] xUnit.net VSTest Adapter v3.1.4+50e68bbb8b (64-bit .NET 10.0.15)
[xUnit.net 00:00:00.84]   Starting:    complianceApi.Tests
[xUnit.net 00:00:01.55]   Finished:    complianceApi.Tests
  complianceApi.Tests test net10.0 succeeded (3.5s)

Test summary: total: 3, failed: 0, succeeded: 3, skipped: 0, duration: 3.4s
```

| Test Case | Scenario | Verified Outcome |
| :--- | :--- | :--- |
| `StandardTransfer_AutoApprovesWithExactFee` | `£450` domestic transfer (`GB`) | Exact `1.5%` fee (`£6.75`), auto-cleared (`APPROVED`) |
| `WatchlistAndHighRiskCountry_BlocksOpsAnalystAndDraftsReportForMlro` | `Victor Boute`, `£3,000` → `MM` | `100/100` risk, `£70.00` fee (`1.5%` + `£25` surcharge), `403 Forbidden` block on `OPS_ANALYST`, UK NCA SAR draft generated on `SENIOR_MLRO` rejection |
| `SplitTransfersOver24Hours_FlagsThirdTransferAtTenThousandLimit` | `3x £4,200` within 24 hours | Transfers 1–2 (`£4.2k`, `£8.4k`) auto-approved; Transfer 3 (`£12.6k` ≥ `£10k` UK MLR limit) flagged (`PENDING_REVIEW`) |

<img width="1087" height="220" alt="image" src="https://github.com/user-attachments/assets/69108a82-1bd2-4844-929a-fbdf8a10dd29" />


---
## Engineering Trade-offs

* Single-port hosting (wwwroot/): ASP.NET Core serves the built React app straight from :5000, avoiding CORS issues and extra ports during local runs.
* No LLM wait on clean payments: Low-risk transfers skip Semantic Kernel completely so normal payments clear fast even if external APIs slow down.

---

## Project Structure
```diff
@@ payment-compliance-orchestrator/ @@

+ ├── .env.example
  ├── .gitignore
  ├── PaymentComplianceOrchestrator.slnx
+ ├── kernal_compliance.csproj     # ASP.NET Core .NET 10 web API project
+ ├── program.cs                   # Routes, sanctions/limit rules, HTTP 403 checks & Semantic Kernel
+ ├── complianceApi.Tests.csproj   # xUnit test project
+ ├── PipelineEvalTests.cs         # Integration tests for fees, 403 role blocks & 24h limits
+ ├── app.tsx                      # React compliance review console
+ ├── main.tsx                     # React entry point
+ ├── index.html
+ ├── package.json
  └── README.md
```
