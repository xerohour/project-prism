# Project Prism

A searchable, cross-referenced archive of channeled transcripts from
Ra, Seth, Q'uo, Michael, and the Hathors — Ask (cross-source Q&A with
AI synthesis), Cosmic Debate, Browse, Learn, and a topic index.

Fork of [beautifulpinkcandyfloss-max/project-prism](https://github.com/beautifulpinkcandyfloss-max/project-prism),
whose live app is at https://project-prism.streamlit.app/.

## Deploy your own copy (Streamlit Community Cloud)

1. Go to https://share.streamlit.io and sign in with GitHub.
2. **Create app** → pick this repository, branch `main`, main file
   path `app.py`.
3. In **Advanced settings → Secrets**, add your Gemini API key
   (free from https://aistudio.google.com/apikey):

   ```toml
   GEMINI_API_KEY = "your_key_here"
   ```

4. Deploy. On first boot the app downloads the prebuilt archive data
   (`processed_data/`, ~365 MB) automatically — no data secret is
   required. To use your own data build instead, publish
   `processed_data.zip` as a GitHub Release asset (see the docstring
   in `ensure_data.py`) and add to Secrets:

   ```toml
   PRISM_DATA_URL = "https://github.com/<user>/<repo>/releases/download/<tag>/processed_data.zip"
   ```

The Gemini key powers Ask and Debate (embeddings + synthesis).
Browse, Learn, and Topics work without it.

## Run locally

```bash
pip install -r requirements.txt
echo "GEMINI_API_KEY=your_key_here" > .env
streamlit run app.py
```

First run downloads the prebuilt data the same way as the cloud
deploy. To rebuild the data from raw sources instead, see
`README_SCRAPER.md` and `run_pipeline.py`.
