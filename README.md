# Diamond Wiki

The metadata enabled wiki engine.

## Working on the Wiki Engine

### Environment Setup

First, follow the official [`uv` install
instructions](https://docs.astral.sh/uv/getting-started/installation/).

Install Python requirements:

    $ uv sync --locked

Prepare the database:

    $ uv run flask -A diamond.app db upgrade
    $ uv run flask -A diamond.app load-fixtures

Run the wiki engine:

    $ uv run flask -A diamond.app run

### Formatting

Black and isort are installed with the development dependencies. Run isort
first to sort and group imports, then run Black to format the Python code.
isort uses Black's import layout so the tools agree on line wrapping.

    $ uv run --locked isort diamond migrations tests conftest.py
    $ uv run --locked black diamond migrations tests conftest.py

### Testing

    $ uv run --locked pytest


## Configuration

Configuration is entirely done through environment variables (which means the
code base is friendly with most PaaS and orchestration solutions).

Here's a full list of supported environment variables:

- `SQL_DEBUG`: Enable output of SQL statements. Set to `yes` to enable. Should
  not be set on production.
- `FLASK_DEBUG`: Enable pretty exceptions and automatic code reloading while
  hacking Diamond Wiki. Set to `yes` to enable. Must not be set on production.
- `DATABASE_URL`: Database connection credentials. Defaults to
  `sqlite:///diamond.db`.
- `REDIS_URL`: Redis connection credentials. Defaults to `redis://mock` which
  doesn't require Redis to work.
- `SECRET_KEY`: Secret key for encrypting and signing things. Defaults to a
  random value.
- `MAIL_SERVER`: SMTP server address and port.
- `MAIL_USE_TLS`: Whether or not the SMTP server supports TLS.
- `MAIL_USE_SSL`: Whether or not the SMTP server supports SSL.
- `MAIL_USERNAME`: SMTP user name.
- `MAIL_PASSWORD`: SMTP password.
- `MAIL_DEFAULT_SENDER`: Default sender used for all communication with users,
  for example: `Diamond Wiki <diamond-wiki@example.com>`.

When running Diamond wiki through Gunicorn (on Heroku for example) or directly
through Python (`python -m diamond`), the following variables are taken into
account: `HOST`, `PORT`.

When using `scripts/diamond.sh run`, the host and port can be configured
through command-line options. Furthermore, `scripts/diamond.sh` supports an
`.env` file that is able to export environment variables, making development
easier (it then prints its content):

    $ scripts/diamond.sh run
     * Reading .env
       | export FLASK_DEBUG=
       | export SECRET_KEY=xxx
     * Serving Flask app "diamond"
     * Running on http://127.0.0.1:5000/ (Press CTRL+C to quit)


## Testing

Although full code base coverage is the goal, testing is a work in progress.

### Manual tests using `pytest`

Run the tests in the project's uv environment:

    $ uv run pytest

### Manual tests using `tox`

Run the tests in a separate Python 3.12 environment:

    $ uvx tox
