# Continue on another machine

The reviewed retrieval improvements and password-protected 50-company demo are
merged into `main` ([PR #19](https://github.com/evanlewis04/financial-filing-market-intelligence/pull/19),
[PR #20](https://github.com/evanlewis04/financial-filing-market-intelligence/pull/20)).
Clone `main` for the complete published application and pinned demo artifact.

## Clone and install

Use Python 3.13 (3.12 also passed the merged PR checks). In a terminal:

```sh
git clone https://github.com/evanlewis04/financial-filing-market-intelligence.git
cd financial-filing-market-intelligence
python -m venv venv
```

Activate the environment in PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

Or on macOS/Linux:

```sh
source venv/bin/activate
```

For development and the full verification workflow:

```sh
python -m pip install -r requirements.txt
python scripts/verify.py
```

For running only the demo, install `deploy/requirements.txt` instead. That slim
environment does not include the full development/test toolchain. Recreate the
environment on the destination; do not copy a Windows virtual environment.

## Run the included demo

The clone includes `artifacts/demo_slice/`: 50 companies, 26,354 chunks and 25,582
vectors. No SEC download or embedding rebuild is needed. The loader verifies its
manifest and snapshot before serving it. This is a historical snapshot, with the
newest cached filing dated August 5, 2026; it is not a current market feed.

Create `.streamlit/secrets.toml` in the repository (already ignored by Git):

```toml
APP_PASSWORD = "choose-a-private-demo-password"
# Optional: copy actual values privately from your existing configuration.
# OPENAI_API_KEY = "your-existing-key"
# VOYAGE_API_KEY = "your-existing-key"
```

```sh
python -m streamlit run deploy/streamlit_app.py --server.address 127.0.0.1
```

Open the printed local URL and enter the password. Without provider keys, use
lexical retrieval and leave generated answers unchecked. Voyage query embeddings
and OpenAI generated answers use their respective configured API keys and credits.
Restart after changing provider secrets. The password is required even locally
for this demo entrypoint.

Try AAPL gross-margin drivers and inspect the cited filing periods. The market
panel is separately labeled; an offline sample is not live market data. See
[hosted-demo.md](hosted-demo.md) for coverage, quality limitations and validation.

## Bring the full local project data if needed

Git includes source, tests, configuration templates and the pinned demo. It does
not include the full 503-company local corpus, private keys, runtime outputs or
virtual environments. A fresh clone is sufficient for the included demo, but
will not reproduce every full-corpus experiment from this computer.

To retain the full cached corpus, copy the following from the original
`C:\Users\aruba\.buzz\REPOS\filings-market-intelligence` checkout to the same
relative paths in the new clone, using a private file-transfer method:

- `data/filings/` (raw, parsed, chunks, snapshots and ingestion checkpoints).
- `data/vector_cache/` and `data/packed/`, if present, preserving matching corpus
  and vector artifacts together.
- Any local `data/snapshots/`, `artifacts/rag_eval/` or `reports/` you want to retain.
- `.env` for private local ingestion/provider configuration. For the hosted demo,
  the existing private secrets file is in the separate
  `C:\Users\aruba\.buzz\REPOS\filings-hosted-demo\.streamlit\secrets.toml` worktree.

Keep credentials out of Git. Copy data while ingestion is stopped so manifests
and files remain consistent. Do not overwrite the committed demo artifact with
full-corpus files. After transfer, the full-corpus local UI uses:

```sh
python -m streamlit run scripts/financial_rag_brief_view.py
```

Alternatively, build a new smaller local corpus using the README's SEC ingestion
commands; that produces a new dataset, not an exact replay of the old cache.

## Remaining work beyond this handoff

Public deployment and actual hosted startup/memory/login/cited-answer acceptance
have not been verified. The selected hosting handoff is Streamlit Community Cloud,
`main`, `deploy/streamlit_app.py`, Python 3.13, with private secrets. Add a live
README link only after host acceptance. Full-corpus startup optimization remains
deferred; see the measured limitations in [hosted-demo.md](hosted-demo.md).
