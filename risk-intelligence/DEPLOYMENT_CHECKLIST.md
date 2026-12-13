# Deployment Checklist

## What is already in GitHub

- Repository: `Luq-Builds-5055/Archive---Ihs`
- Branch: `risk-intelligence-app`
- App folder: `risk-intelligence/`
- Streamlit entry point: `risk-intelligence/app.py`
- Dependencies: `risk-intelligence/requirements.txt`
- Runtime: Python 3.12
- Five verified source-bundle parts are stored alongside the entry point. The downloadable ZIP also contains the full readable source file.

## Publish the live application

1. Open [Streamlit Community Cloud](https://share.streamlit.io/) and sign in with the GitHub account that can access the repository.
2. Select **Create app**.
3. Repository: `Luq-Builds-5055/Archive---Ihs`
4. Branch: `risk-intelligence-app`
5. Main file path: `risk-intelligence/app.py`
6. Open **Advanced settings → Secrets** and add:
   ```toml
   GEMINI_API_KEY = "YOUR_GEMINI_API_KEY"
   ```
7. Deploy. Streamlit will generate the public app URL.
8. Open the URL in a private/incognito browser and test with public, non-confidential sources.

Never commit an API key or Streamlit secrets file to GitHub.

## Screenshots to capture from the live app

The included PNGs are illustrative interface previews, not live execution evidence. After deployment, capture genuine browser screenshots showing:

1. Source Library after uploading a PDF and retrieving at least one web page.
2. A completed SWOT, Value Chain or VRIO analysis with source IDs.
3. A completed PESTEL or Porter's Five Forces analysis with source IDs.
4. The generated 5 × 5 risk map with actual risk markers.
5. The editable risk register with scores, treatments and owner roles.
6. The export page and a successful CSV or Excel download.

## Final check before submission

- [ ] Public app URL opens in an incognito browser.
- [ ] Gemini API key is stored only in Streamlit Secrets.
- [ ] Document upload works.
- [ ] Public URL retrieval works.
- [ ] At least one internal and one external analysis run successfully.
- [ ] The register and map are generated from those analyses.
- [ ] Editing a score updates the risk map.
- [ ] CSV and Excel exports open correctly.
- [ ] User guide and limitations are included.
- [ ] Static previews are supplemented or replaced with live screenshots.
