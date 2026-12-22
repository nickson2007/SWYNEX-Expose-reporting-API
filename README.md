# SWYNEX – Task 3: Expose Reporting API

## Project
A simulated invoice-processing reporting API built with Python, FastAPI and pandas. It summarizes invoice values by `customer_code` and returns clear HTTP errors for invalid requests.

All records are fictional practice data supplied with the assignment. No real customer data, credentials, production systems or external services are used.

## Features
- `GET /reports/customers`: reads the supplied `practice-data.csv` and returns a customer-wise summary.
- `GET /reports/customers?customer_code=Customer%20Code%201`: filters the report to one customer.
- `POST /reports/customers`: accepts a JSON array of invoice records and returns the same summary.
- `GET /health`: simple health check.
- `GET /docs`: interactive Swagger API documentation.
- Validation errors use HTTP 400 for an empty list and HTTP 422 for invalid invoice records.

## Input fields and assumptions
The field names are preserved from `data-dictionary.csv` and the supplied practice input.

| Field | Interpretation / validation |
|---|---|
| `invoice_id` | Text identifier; required and unique within one request/report |
| `date` | ISO date (`YYYY-MM-DD`) |
| `customer_code` | Fictional customer grouping key; required |
| `quantity` | Positive whole number |
| `unit_price` | Numeric, zero or greater; currency is not specified by the source |
| `tax_rate` | Percentage from 0 through 100 |

Calculation decisions:
- `subtotal = quantity × unit_price`
- `tax_amount = subtotal × tax_rate ÷ 100`
- `total_amount = subtotal + tax_amount`
- Values are rounded to 2 decimal places in the grouped report.
- The customer summary includes invoice count, total quantity, subtotal, tax amount and total amount.
- No currency symbol is added because the supplied dataset does not identify a currency.
- The input rows are not rewritten; the API computes a separate summary.
- Duplicate invoice IDs are rejected within the submitted batch to avoid double counting.

## Project files
- `practice-data.csv` – original supplied 160-row practice dataset.
- `mock-input.json` – supplied JSON input (160 records).
- `data-dictionary.csv` – supplied field guide.
- `main.py` – API implementation.
- `customer-summary.csv` – generated summary from the supplied CSV.
- `sample-api-response.json` – example GET API response.
- `validation-results.csv` – expected and observed validation evidence.
- `test_api.py` – automated API tests.
- `test-results.txt` – recorded test run.

## Setup and run
Python 3.10+ is recommended.

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
uvicorn main:app --reload
```

Open `http://127.0.0.1:8000/docs` to try the endpoints.

Example POST request:
```bash
curl -X POST "http://127.0.0.1:8000/reports/customers" \
  -H "Content-Type: application/json" \
  --data-binary "@mock-input.json"
```

Run validation tests:
```bash
python -m pytest -q
```

## Validation result
Four automated tests passed:
1. Normal input: all 160 invoices were summarized across 5 customers.
2. Empty input: HTTP 400 with a clear error message.
3. Tax rate above the allowed 0–100 range: HTTP 422 validation error.
4. GET endpoint: successfully loaded the supplied CSV and returned 5 customer summaries.

See `validation-results.csv`, `test-results.txt` and `sample-api-response.json` for evidence.

## Limitations
- This is a local demonstration API, not a production invoice platform.
- The dataset does not specify currency, so amounts are reported in unspecified source units.
- No database, authentication, authorization, persistence, invoice upload UI, or deployment is included.
- Tax treatment is a simple percentage calculation for this exercise and is not tax/legal advice.
- The API does not verify whether customer codes or invoice dates correspond to any external system.
