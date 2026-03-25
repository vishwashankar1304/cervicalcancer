Cervical AI - minimal Flask app

Files added: app.py, models.py, utils.py, templates/, requirements.txt

Quick start (Windows cmd.exe):

1. Create a virtual environment and install dependencies:

   python -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
https://chatgpt.com/share/69575a6e-baf0-8002-9465-03e633ac439c
2. Run the app:

   python app.py

The app will be available at http://127.0.0.1:5000/

Notes:
- This is a minimal scaffold. The prediction function in `utils.py` is a stub and should be replaced with real model loading/inference.
- For production don't use the built-in Flask server and set a secure FLASK_SECRET environment variable.
