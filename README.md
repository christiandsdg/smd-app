# smd-app

Personal finance ledger: balances, spending and monthly reports from a CSV file of bank transactions. It has a command line, a web API, a web page, and runs in containers with Docker Compose.

## Requirements

- [uv](https://docs.astral.sh/uv/) (it installs Python 3.14 and the dependencies)
- [Docker](https://www.docker.com/) to run the application in containers

## Run it on your laptop

Load the transactions of the CSV file into a SQLite database, `ledger.db`:

    uv run ledger import

Then use the command line:

    uv run ledger balance     # balance of each account
    uv run ledger spending    # spending by category
    uv run ledger months      # net change of each month
    uv run ledger add checking -12.50 restaurants "Lunch with a client" --date 2026-03-31

### The web API and the page

Start the API in one terminal:

    uv run fastapi dev src/ledger/api.py

The API is at http://localhost:8000/api, with its documentation at http://localhost:8000/docs.

Serve the page in a second terminal:

    uv run python -m http.server 5500 --directory frontend

Then open http://localhost:5500. The page shows the balances and the transactions, records a transaction with a form, and deletes one with a button.

## Run with Docker

The API, a PostgreSQL database and the page (served by nginx) start together with Docker Compose.

1. Copy the example settings and choose a password:

       cp .env.example .env

   Then edit `.env` and set `POSTGRES_PASSWORD`. `.env` is never committed.

2. Start everything:

       docker compose up --build

3. Open the page at http://localhost:8080. The API is at http://localhost:8000/api.

4. Load the CSV file into the database (use your password from `.env`):

       DATABASE_URL=postgresql://ledger:<password>@localhost:5432/ledger uv run ledger import

Stop it with `docker compose down`. The data is kept in the volume `pgdata`, so it survives a restart; `docker compose down -v` deletes it.

## Settings

The settings are read from environment variables in `src/ledger/settings.py`, with defaults for development:

| Variable | Default | In Docker Compose |
|---|---|---|
| `DATABASE_URL` | `sqlite:///ledger.db` | PostgreSQL in the service `db` |
| `CORS_ORIGINS` | `http://localhost:5500,http://127.0.0.1:5500` | `http://localhost:8080` |

## Tests and checks

    uv run pytest
    uv run ruff check
    uv run ruff format --check

The tests use a SQLite database in memory, so they never touch `ledger.db` and need no Docker. GitHub Actions runs Ruff and the tests on every pull request and every push to `main`.

## Project structure

    src/ledger/
        models.py     the Transaction
        db.py         the tables and the connection to the database
        settings.py   the settings, from environment variables