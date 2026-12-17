<picture><img src=".github/cover.svg" width="100%" alt="Karthik Voice Bot"></picture>

**Karthik Voice Bot** answers questions about Karthik Samak’s projects and technical experience. The browser handles speech input and playback. Flask receives the transcript and requests a reply from Groq.

[Flask application](app.py) · [Speech controls](static/script.js) · [Template](templates/index.html) · [Dependencies](requirements.txt)

## Run locally

Create a fresh local environment with Python and install the packages.

```sh
python -m venv .venv
```

Activate with `source .venv/bin/activate` on macOS or Linux, or `.\.venv\Scripts\Activate.ps1` in PowerShell.

```sh
python -m pip install -r requirements.txt
```

Set `GROQ_API_KEY` in the Flask process environment using your own development credentials. Avoid relying on a checked-in environment file. Start the local development server with `python app.py` and visit `http://127.0.0.1:5000/`.

## Check each layer

1. Ask a sample question such as “Which projects use Python?” through the microphone control.
2. Check that the browser displays a transcript and receives an answer.
3. If speech input is unavailable, test the chat route separately. Send a JSON body with a `message` string to `POST /chat`. The response contains a `response` string.

| Symptom | Check |
| --- | --- |
| No transcript | Speech recognition support, microphone permissions and the selected input device |
| Transcript without an answer | Flask logs, network access and the Groq configuration |
| Answer without audio | Browser speech synthesis support and playback permissions |

## Maintenance

Update the profile context in `get_karthik_profile()` when the project list changes. The application sends the transcript to a model provider. Avoid confidential questions and check generated claims before sharing them. Keep debug mode local.

Personal project. All rights reserved.
