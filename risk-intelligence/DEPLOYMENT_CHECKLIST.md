# Deployment Checklist

## GitHub project already prepared

The application has been committed to a dedicated branch, leaving the repository's existing `main` branch unchanged.

- Repository: `Luq-Builds-5055/Archive---Ihs`
- Branch: `risk-intelligence-app`
- App folder: `risk-intelligence/`
- Streamlit entry point: `risk-intelligence/app.py`
- Dependencies: `risk-intelligence/requirements.txt`
- Root Streamlit configuration: `.streamlit/config.toml`
- Runtime: Python 3.12

## Publish the live application

1. Open [Streamlit Community Cloud](https://share.streamlit.io/) and sign in with the GitHub account that can access the repository.
2. Choose **Create app**.
3. Repository: `Luq-Builds-5055/Archive---Ihs`
4. Branch: `risk-intelligence-app`
5. Main file path: `risk-intelligence/app.py`
6. Open **Advanced settings → Secrets** and add:

   ```toml
   GEMINI_API_KEY = "YOUR_GEMINI_API_KEY"
   ```

7. Select Python 3.12 if prompted and deploy. Streamlit will assign the public `streamlit.app` URL.
8. Open the URL in a private/incognito browser and test with public, non-confidential source material.

Never commit API keys, Streamlit secrets or confidential research documents to GitHub. Streamlit Community Cloud supports selecting a repository, branch and entry-point path, and accepts secrets in deployment settings. See [deployment instructions](https://docs.streamlit.io/deploy/streamlit-community-cloud/deploy-your-app/deploy) and [secrets management](https://docs.streamlit.io/deploy/streamlit-community-cloud/deploy-your-app/secrets-management).

## Genuine screenshots to capture after deployment

The included PNGs are illustrative interface previews, not live execution evidence. After deployment, capture browser screenshots showing:

1. Source Library after uploading a PDF and retrieving at least one web page.
2. A completed SWOT, Value Chain or VRIO analysis with source IDs.
3. A completed PESTEL or Porter's Five Forces analysis with source IDs.
4. The generated 5 × 5 risk map with actual risk markers.
5. The editable risk register with scores, treatments and owner roles.
6. The export area and a successful CSV or Excel download.

## Final check before submission

- [ ] Public app URL opens in an incognito browser.
- [ ] Gemini API key is stored only in Streamlit Secrets.
- [ ] Document upload works.
- [ ] Public URL retrieval works.
- [ ] At least one internal and one external analysis run successfully.
- [ ] The risk register and map are generated from those analyses.
- [ ] Editing a score updates the risk map.
- [ ] CSV and Excel exports open correctly.
- [ ] User guide and limitations are included.
- [ ] Static previews are supplemented or replaced with live screenshots.
