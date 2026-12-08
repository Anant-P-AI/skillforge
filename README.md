# SkillForge learning dashboard

A local learning dashboard for recording courses, tracking completion and reviewing weekly study time. The Python backend uses Flask, SQLAlchemy and MySQL. The browser interface calls the API with a bearer token obtained at login.

## Run locally

1. Create a fresh MySQL database named `skillforge`. Give a local database user permission to create and update tables in that database.
2. In `backend/`, copy `.env.example` to `.env`. Enter your database credentials and a private JWT signing secret. You can generate a secret with `python -c "import secrets; print(secrets.token_hex(32))"`.
3. In a virtual environment, run the following commands from `backend/`:

```sh
python -m pip install -r requirements.txt
python app.py
```

The app creates its tables from the SQLAlchemy models on first launch. In a second terminal, run `python -m http.server 8000 --bind localhost --directory FrontEnd` from the repository root. Open <http://localhost:8000/signup.html>, create a local account and sign in. The frontend expects the API at <http://localhost:5000>. Some interface assets load from a CDN.

## API examples

| Method | Route | Purpose |
| --- | --- | --- |
| POST | `/api/auth/login` | Sign in and obtain a token |
| GET | `/api/courses/my` | Read the signed-in user's courses |
| PATCH | `/api/courses/<id>/progress` | Update course progress |
| GET | `/api/analytics/weekly` | Read daily study hours for the week |

This is an academic application intended for local demonstration.
