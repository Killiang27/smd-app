# smd-app

Personal finance ledger for the command line: balances, spending and monthly reports from a CSV file.

## Run it

    uv run ledger balance
    uv run ledger spending

## Run it with Docker

Needs Docker Desktop. From the root of the repository:

1. Copy the example settings and choose your own password in `.env` (this file is never committed):

        cp .env.example .env

2. Start the application (the API, PostgreSQL and the web page):

        docker compose up --build

3. Open the page at http://localhost:8080. The API is at http://localhost:8000 (documentation at http://localhost:8000/docs).
4. Load the CSV file into PostgreSQL, from another terminal (use your password):

        DATABASE_URL=postgresql+psycopg://ledger:<password>@localhost:5432/ledger uv run ledger import

5. Stop it with `docker compose down`. The data stays in the volume `pgdata`; `docker compose down -v` deletes it.

The database URL and the allowed origins are read from the environment variables `DATABASE_URL` and `CORS_ORIGINS` (see `src/ledger/settings.py`).

## Roadmap

- Monthly report of income and spending
- A database instead of a CSV file
- A web API and a dashboard

## Author

Killiang27
