# BlogFlow

A blogging web app built with FastAPI, SQLAlchemy and Jinja2. It serves both server-rendered pages and a JSON API, and stores data in SQLite.

## Features

- Server-rendered pages: home feed, single post, and per-user post list
- JSON API for users and posts, with request/response validation via Pydantic
- Custom error pages (HTML) and JSON errors for `/api` routes
- SQLite storage through SQLAlchemy 2.x models
- Interactive API docs at `/docs`

## Tech stack

- Python 3.14+
- FastAPI
- SQLAlchemy
- Pydantic
- Jinja2
- SQLite
- [uv](https://docs.astral.sh/uv/) for dependency management

## Getting started

```bash
git clone https://github.com/<Shahala-Jasmin25>/BlogFlow.git
cd BlogFlow
uv sync
uv run fastapi dev src/blogflow/main.py
```

Then open <http://localhost:8000>. The SQLite database (`blog.db`) is created automatically on first run.

## Pages

| Route | Description |
|---|---|
| `/` or `/posts` | Home feed with all posts |
| `/posts/{post_id}` | A single post |
| `/users/{user_id}/posts` | All posts by one user |

## API

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/users` | Create a user |
| GET | `/api/users/{user_id}` | Get a user |
| GET | `/api/users/{user_id}/posts` | List a user's posts |
| GET | `/api/posts` | List all posts |
| POST | `/api/posts` | Create a post |
| GET | `/api/posts/{post_id}` | Get a post |

Full interactive documentation is available at <http://localhost:8000/docs>.

## Project structure

```
src/blogflow/
├── main.py        # App, routes, exception handlers
├── models.py      # SQLAlchemy models (User, Post)
├── schemas.py     # Pydantic schemas
├── database.py    # Engine, session, Base
├── templates/     # Jinja2 templates
├── static/        # CSS and default assets
└── media/         # User uploads (not committed)
```

## Roadmap

- Authentication
- Edit and delete posts
- Profile picture uploads
- Pagination
