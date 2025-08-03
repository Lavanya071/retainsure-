# URL Shortener Service

A simple Flask-based URL shortening service like bit.ly or TinyURL.

## Features

- Shortens long URLs to 6-character codes
- Redirects using short codes
- Tracks click count and creation time
- In-memory storage (no DB)

## Getting Started

```bash
pip install -r requirements.txt
python -m flask --app app.main run
