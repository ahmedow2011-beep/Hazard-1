# HAZARD 11 — Python website

This project uses Flask (Python) to serve the HAZARD 11 demonstration interface.

## Run on a computer

1. Install Python 3.11 or newer.
2. Open a terminal in this folder.
3. Run:

   ```bash
   pip install -r requirements.txt
   python app.py
   ```

4. Open http://127.0.0.1:5000 in a browser.

## Publish so it opens in Safari

A simple route is GitHub + Render:

1. Create a GitHub account and a new repository.
2. Upload all project files and the `templates` folder.
3. On Render, create a **New Web Service** and connect that repository.
4. Set:
   - Runtime: Python
   - Build command: `pip install -r requirements.txt`
   - Start command: `gunicorn app:app`
5. Deploy. Render will provide a public `https://...onrender.com` address.
6. Open that HTTPS address in Safari on the iPhone.

The first visit on a free hosting plan may take a little time while the service wakes up.

## Important

This is a sound-effects demonstration interface. It does not control real vehicle equipment and should not be connected to a vehicle.
