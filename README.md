# AgroVerseMini

A small farming helper web app built with Flask. One launcher starts four tools:

| Tool | File | Port |
|---|---|---|
| AI chatbot (Gemini, with speech and translation) | `chatbot.py` | 5001 |
| Crop recommendation (scikit-learn model) | `crop.py` | 5002 |
| Plant disease help | `disease.py` | 5003 |
| Farmer community board | `community.py` | 5004 |

## Run

```bash
pip install -r requirements.txt
python app.py
```

`app.py` starts the four services and opens the landing page in the browser.
