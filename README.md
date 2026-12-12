# Windows Python — Escrow signer check

A small Windows Python project (Python) for this. Verifies signers before releasing escrow documents.

A live selfie during the session is matched to the ID uploaded earlier, then docs unlock.

Biometrics are handled by the FaceOnLive engine; this repo is mostly glue around it.

## Getting started

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the liveness service on port 8093.
3. Run `python app.py` and open http://127.0.0.1:8000.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Worth knowing

The liveness service has no auth either. Bind it to localhost unless you have a gateway.

## Going further

The end-to-end flow this is carved out of lives at [idv-agent](https://github.com/faceonlive/idv-agent).

Only tested on the hardware I had around, so your mileage may vary.
