# Flask Service

A modular Python backend service example using Flask, SQLAlchemy, Pydantic and database migrations.

## Technology

- Python · Flask · Flask-RESTful
- SQLAlchemy and PostgreSQL (psycopg2)
- Pydantic for validation and serialization
- Alembic and Flask-Migrate
- Flask-Admin and Flask-Mail

## Repository structure

| Path | Purpose |
| --- | --- |
| `app/controllers/` | Controller modules |
| `app/main/` | Application modules |
| `app/models/` | Data models |
| `app/serializers/` | Serialization modules |
| `app/services/` | Service layer |
| `app/migrations/` | Database migrations |
| `app/utils/` | Shared utilities |
| [`requirements.txt`](requirements.txt) | Pinned dependencies |
| [`manage.py`](manage.py) | Historical management entry point |
| `test/` | Test directory |

## Local development

Create an isolated environment before installing dependencies:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Review the application configuration and set up a local database before running the service.

This repository uses historical dependencies and a legacy Flask-Script management entry point. The original startup and migration workflow may require changes for compatibility with the currently pinned Flask and Flask-Migrate versions.

The original management commands were:

```bash
python manage.py runserver
python manage.py db upgrade head
```

These commands are retained for reference; they have not been verified with the current dependency set. Do not deploy this example without a dependency and security review.

## Learning resources

- [Flask documentation](https://flask.palletsprojects.com/)
- [SQLAlchemy documentation](https://docs.sqlalchemy.org/)
- [Alembic documentation](https://alembic.sqlalchemy.org/)
- [REST APIs with Flask and Python](https://www.udemy.com/rest-api-flask-and-python/)
- [The Ultimate Flask Course](https://www.udemy.com/the-ultimate-flask-course)
- [Course certificate](https://www.udemy.com/certificate/UC-CYMYZILZ/)

## License

[MIT](LICENSE)
