# Strategic Risk Intelligence — Anthropic

A Streamlit + Google Gemini academic prototype for source-based strategic analysis and risk assessment.

## Features

- Upload PDF, DOCX, TXT, Markdown, CSV and HTML documents.
- Retrieve text from publicly accessible web pages.
- Generate internal analysis: SWOT, Value Chain and VRIO.
- Generate external analysis: PESTEL and Porter's Five Forces.
- Convert analyses into a preliminary risk register using Gemini.
- Plot inherent and residual exposure on a 5 × 5 likelihood/impact matrix.
- Edit the register and export CSV, Excel and JSON.

## Deploy this branch to Streamlit Community Cloud

This project is committed to a dedicated branch, leaving the repository's existing `main` branch unchanged.

1. Open [Streamlit Community Cloud](https://share.streamlit.io/) and sign in with the GitHub account that has access to this repository.
2. Choose **Create app**.
3. Repository: `Luq-Builds-5055/Archive---Ihs`
4. Branch: `risk-intelligence-app`
5. Main file path: `risk-intelligence/app.py`
6. In **Advanced settings → Secrets**, add:
   ```toml
   GEMINI_API_KEY = "YOUR_GEMINI_API_KEY"
   ```
7. Select Python 3.12 if prompted, then deploy. Streamlit will assign a public `streamlit.app` URL.
8. Test upload, URL retrieval, both analysis types, risk generation, editing and exports.

Never commit the API key, Streamlit secrets, confidential documents or personal information.

## Source layout

- `app.py` is the Streamlit entry point. It loads the compressed source bundle in `app_source.part01.b64` through `app_source.part05.b64`.
- The complete readable `app.py` source is also provided in the downloadable application ZIP package.
- `requirements.txt`, `.python-version` and `.streamlit/config.toml` configure the hosted environment. A root `.streamlit/config.toml` is included for Community Cloud.

## Run locally using the downloadable package

The application ZIP contains the readable source file and full documentation. Extract it, install dependencies from `requirements.txt`, set `GEMINI_API_KEY` as an environment variable and run `streamlit run app.py`.

## Risk scoring

Likelihood and impact are scored from 1–5. Score = likelihood × impact. The illustrative bands are 1–4 Low, 5–9 Moderate, 10–16 High and 17–25 Critical. Calibrate them to the organisation's risk appetite before operational use.

## Limitations

The app analyses only successfully extracted documents and supplied URLs; it does not independently search the whole web. Scanned PDFs are not OCR processed. AI output may be inaccurate or incomplete. Source IDs support traceability but do not verify claims. Risk scores are judgement-based. Session data is not persisted. There is no authentication, role-based access control or formal audit log. Do not upload confidential or personal data.

This is an academic decision-support prototype, not a substitute for risk-owner judgement, legal advice, audit or management approval.
