# Flask Hello World App

A simple Flask application deployed to DigitalOcean App Platform.

## Features

- Simple "Hello World" route at `/`
- Health check endpoint at `/health`

## Local Development

1. Create a virtual environment:
```bash
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Run the app:
```bash
python app.py
```

The app will be available at http://localhost:8080

## Deployment

This app is configured for deployment to DigitalOcean App Platform.

