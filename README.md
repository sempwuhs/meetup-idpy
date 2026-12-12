# ID reader Python — Marketplace meetup check

Lets two people confirm each other before a sale meetup. Built for ID reader Python in Python.

Each party verifies a selfie in-app so both know the other matches their profile photo.

The face matching runs through the FaceOnLive SDK, so photos never leave your device or server.

## Running it

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the document service on port 8082.
3. Run `python app.py` and open http://127.0.0.1:8000. Test with documents you're allowed to use.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Gotchas

The result is the raw engine JSON, so read `errorCode` and not the HTTP status.

## See also

The end-to-end flow this is carved out of lives at [idv-agent](https://github.com/faceonlive/idv-agent).

Only tested on the hardware I had around, so your mileage may vary.
