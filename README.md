# djangoApp – Django web services projects

Projects from my web services course (ISET Bizerte, 2023), built with Django 4.2 and SQLite.

| Project | What it does |
| --- | --- |
| [`gestion_grandeur`](./projets/gestion_grandeur) | Manages physical quantities (name, unit, min/max range) and the timestamped measurements recorded for each one. The data model behind a simple sensor-monitoring backend. |
| [`meetings_planner`](./projets/meetings_planner) | Books meetings into rooms, with date, start time, duration, floor and room number. |
| [`helloworld`](./projets/helloworld) | First Django project: pages app, routing and views. |

## Run a project

```bash
cd projets/meetings_planner
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

The `SECRET_KEY` values in `settings.py` are Django's auto-generated development keys. Don't reuse them in production.
