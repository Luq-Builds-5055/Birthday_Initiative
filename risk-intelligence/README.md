# Strategic Risk Intelligence

A Streamlit + Google Gemini academic prototype for source-based Anthropic strategic analysis and risk mapping.

## Deployment
Use this folder as the Streamlit app root. In Streamlit Community Cloud choose `risk-intelligence/app.py` as the entry point. Configure `GEMINI_API_KEY` in Streamlit app secrets:

```toml
GEMINI_API_KEY = "YOUR_GEMINI_API_KEY"
```

Read `DEPLOYMENT_CHECKLIST.md` before publishing. Never commit API keys or confidential research material.

## Scope
Document and URL ingestion; SWOT, Value Chain, VRIO, PESTEL and Porter's Five Forces; 5x5 inherent/residual risk map; editable risk register; CSV/Excel/JSON exports.

This is an academic decision-support prototype. Validate source claims, scoring, controls and risk-owner decisions. See `Strategic_Risk_Intelligence_User_Guide.pdf` for operating instructions and limitations.
