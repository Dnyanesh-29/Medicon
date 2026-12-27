<div align="center">

# Medicon

**Understand your hospital bill, line by line.**

Upload a bill, compare charges with India’s Central Government Health Scheme (CGHS)<br>
reference rates, and see which items deserve a closer look.

<p>
  <img alt="Next.js 16" src="https://img.shields.io/badge/Next.js-16-0f172a?style=flat-square&amp;logo=nextdotjs&amp;logoColor=white">
  <img alt="FastAPI" src="https://img.shields.io/badge/API-FastAPI-087f74?style=flat-square&amp;logo=fastapi&amp;logoColor=white">
  <img alt="Google Cloud Vision and Gemini" src="https://img.shields.io/badge/AI-Vision%20%2B%20Gemini-3156a3?style=flat-square&amp;logo=googlecloud&amp;logoColor=white">
</p>

<a href="#what-you-can-do">Features</a> ·
<a href="#how-it-works">How it works</a> ·
<a href="#quick-start">Quick start</a> ·
<a href="#try-a-sample-bill">Sample bills</a> ·
<a href="#api-reference">API</a>

</div>

---

## What you can do

| | |
| :--- | :--- |
| **Read an itemized bill** | Upload a PNG, JPEG, WebP, or PDF to extract line items, quantities, charges, and visit details. |
| **Compare what you were charged** | See matched procedures, billed amounts, CGHS reference prices, and the difference for each matched item. |
| **Review billing anomalies** | Check unusual quantities, inconsistent dates or totals, missing billing details, and charges flagged by the rate rules. |
| **Check hospital and claim context** | Look up hospitals in the bundled CGHS directory, see the recorded accreditation status, and review a claim-readiness checklist. |
| **Ask about a result** | Use the Gemini chat in the analysis report to ask about a specific charge or why an item was flagged. |

## How it works

```mermaid
flowchart LR
    A["Image or PDF"] --> B["Cloud Vision<br/>Text extraction"]
    B --> C["Gemini<br/>Structured bill"]
    C --> D["CGHS matching<br/>Hospitals and rates"]
    D --> E["Audit report<br/>Prices and flags"]
    E --> F["Gemini chat<br/>Questions about the bill"]
```

The [rate matcher](backend/app/services/validator.py) skips summary rows that have no direct procedure equivalent. It checks curated aliases first, then uses category-aware semantic search with SentenceTransformers, Gemini reranking when available, and fuzzy matching as a fallback. The [analyzer](backend/app/services/analyzer.py) uses the hospital match and recorded accreditation status to select rates or show reference-only comparisons.


## Quick start

You’ll need **Python 3.11**, **Node.js 22** with npm, a Google Cloud project with **Cloud Vision API** enabled, a service-account credentials JSON file for Vision, and a **Gemini API key**. Install **Poppler** and put its executables on your `PATH` if you want PDF support. Image uploads don’t need Poppler.

### 1. Clone the repository

```bash
git clone https://github.com/Dnyanesh-29/Medicon-Medical_Bills_Analyzer_with_AI_Precision.git medicon
cd medicon
python -m venv .venv
```

If you have multiple Python versions, run the virtual environment command with `python3.11` or use `py -3.11 -m venv .venv` on Windows.

### 2. Configure the backend

Create a `.env` file in the repository root. Replace the two Google credential placeholders with your values. Keep the credential file and API key private.

```dotenv
GOOGLE_API_KEY=your_gemini_api_key
GOOGLE_APPLICATION_CREDENTIALS=/absolute/path/to/vision-service-account.json
HOSPITALS_JSON_PATH=cghs_hospitals_basic.json
RATES_JSON_PATH=cghs_rates.json
```

On Windows, use an absolute credentials path such as `C:/path/to/vision-service-account.json`. The two data paths above resolve from the repository root.

### 3. Start FastAPI

Run these commands from the repository root.

```bash
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m uvicorn --app-dir backend app.main:app --reload --port 8000
```

<details>
<summary>Windows PowerShell commands</summary>

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m uvicorn --app-dir backend app.main:app --reload --port 8000
```

</details>

The first start may take longer while SentenceTransformers downloads its model and builds the reference embeddings. Open the [health endpoint](http://localhost:8000/api/v1/health) and check the individual service statuses before uploading.

### 4. Start the web app

Open a second terminal at the repository root.

```bash
cd frontend
npm ci
npm run dev
```

Open [Medicon](http://localhost:3000) or go straight to [Upload a bill](http://localhost:3000/upload).

<details>
<summary>Local ports and the optional Streamlit interface</summary>

The Next.js API client defaults to `http://localhost:8000`. To change its base URL, set `NEXT_PUBLIC_API_URL` in `frontend/.env.local`. The chat component currently calls port 8000 on localhost directly, so keep that port for the full local workflow.

For the alternative [Streamlit interface](backend/exui.py), leave FastAPI running and execute `python -m streamlit run backend/exui.py` from the repository root using the same virtual environment.

</details>

## Try a sample bill

1. Open [`fake_bill_quantity.html`](fake_bill_quantity.html) from your local clone in a browser and take a screenshot of the itemized table and bill header. You can also print it to PDF if Poppler is installed.
2. Upload the screenshot or PDF. The web uploader accepts one file up to **10 MB**, and PDF OCR reads the **first five pages**.
3. Open the **Itemized Audit** and check which quantities were extracted and which descriptions matched reference procedures. Use the chat to ask “Which charges should I look at first?”

The repo also includes a [general mock bill](fake_bill.html) and [bill image fixtures](bills/).

## API reference

FastAPI serves interactive [Swagger documentation](http://localhost:8000/docs) when the backend is running.

| Method | Route | Returns |
| :--- | :--- | :--- |
| `POST` | `/api/v1/bills/upload-and-analyze` | Extracted bill data, hospital match, and analysis report |
| `POST` | `/api/v1/bills/extract-only` | Structured bill data from OCR |
| `GET` | `/api/v1/hospitals/list` | Hospital directory with optional name and accreditation filters |
| `GET` | `/api/v1/hospitals/search` | Best directory match for the supplied hospital name |
| `GET` | `/api/v1/stats` | Counts and matching mode for the loaded reference data |
| `GET` | `/api/v1/health` | Backend service status and data counts |
| `POST` | `/api/v1/chat` | Streamed Gemini responses using the analysis context |

Both bill endpoints accept a multipart field named `file`. For example, after saving a synthetic bill as `sample-bill.png` in the repository root, run this from the same directory.

```bash
curl -F "file=@sample-bill.png" http://localhost:8000/api/v1/bills/upload-and-analyze
```

In Windows PowerShell, use `curl.exe` in the same command.

## Repository guide

| Path | Contents |
| :--- | :--- |
| [`frontend/`](frontend/) | Next.js and React web app with the upload flow, audit report, hospital search, and reference-data dashboard |
| [`backend/app/`](backend/app/) | FastAPI endpoints, OCR, rate matching, and billing rules |
| [`cghs_rates.json`](cghs_rates.json) · [`cghs_hospitals_basic.json`](cghs_hospitals_basic.json) | Bundled snapshots used for comparisons and hospital lookup |
| [`manual_overrides.json`](manual_overrides.json) | Curated aliases that map bill descriptions to reference procedures |
| [`public/`](public/) · [`backend/helpers/`](backend/helpers/) | Reference PDFs and spreadsheets with scripts for converting source data |
