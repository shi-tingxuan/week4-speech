# AI Voice Assistant with Groq

A simple voice assistant built with Gradio:

1. **Speech-to-text** – the browser's Web Speech API turns your voice into text.
2. **AI reply** – the text is sent to Groq (`openai/gpt-oss-20b`) for a short answer.
3. **Text-to-speech** – the browser reads the answer aloud.

## Files

| File | Purpose |
|------|---------|
| `app.py` | Gradio app |
| `requirements.txt` | Python dependencies (`gradio`, `groq`) |

## Run locally

```bash
pip install -r requirements.txt
export GROQ_API_KEY=your_key_here      # Windows: set GROQ_API_KEY=your_key_here
python app.py
```

Then open http://localhost:10000 in Chrome or Edge and allow microphone access.

## Deploy on Render

1. Push `app.py` and `requirements.txt` to a GitHub repository (root folder).
2. On Render: **New → Web Service** → select the repository.
3. Settings:
   - Runtime: **Python 3**
   - Build Command: `pip install -r requirements.txt`
   - Start Command: `python app.py`
   - Instance Type: **Free**
4. Add an environment variable: `GROQ_API_KEY` = your Groq API key.
5. Click **Create Web Service** and open the `https://xxx.onrender.com` URL once it is Live.

## Notes

- Get a Groq API key at https://console.groq.com/keys. Never commit the key to GitHub.
- Speech recognition works in Chrome / Edge only (not Firefox) and needs HTTPS or localhost.
- Free Render services sleep after 15 minutes of inactivity; the first visit afterwards may take 30–60 seconds.
