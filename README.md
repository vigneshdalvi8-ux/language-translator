# Language Translator - Render Ready

## Run Locally

### Backend

cd backend
pip install -r requirements.txt
python app.py

Open browser:
http://127.0.0.1:5000

## Deploy on Render

1. Upload project to GitHub
2. Create Web Service on Render
3. Set Root Directory = backend
4. Build Command:
   pip install -r requirements.txt
5. Start Command:
   gunicorn app:app
