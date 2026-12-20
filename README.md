# PyBoot

**Spring Boot–style project bootstrapping for Python, as an early prototype.**

I wanted the "start.spring.io" experience in Python: one command that gives you a running FastAPI service with a sensible layout and no copy-pasting. PyBoot is a small experiment in that direction.

> **Status:** prototype (v0.1). It's a learning project, not a framework. It isn't published on PyPI. The [roadmap](#roadmap) lists ideas, not finished features.

## What's here

| Piece | What it does |
| --- | --- |
| `pyboot-cli init <name>` (`pyboot/cli.py`) | Scaffolds a FastAPI project with a `src/` layout (`main.py`, `routes.py`, `config.py`, a SQLAlchemy `database.py`, and empty `models/`, `services/` and `utils/` folders), installs it, starts Uvicorn and opens the browser. |
| `PyBootApp` (`pyboot/core.py`) | A thin wrapper around FastAPI with a `@app.route(path)` decorator for GET endpoints and an `app.run()` helper. |
| `initializer.py` | A Spring Initializr–style experiment: a FastAPI endpoint, `GET /generate?name=demo&dependencies=db,mq,ml`, that writes a starter project with optional database, RabbitMQ and ML stubs and zips it. |

## Quick start

```bash
git clone https://github.com/kushbajpai/pyboot
cd pyboot
pip install -e .

pyboot-cli init my_service   # scaffolds ./my_service, installs it and starts it on :8000
```

Or use the app wrapper directly:

```python
from pyboot.core import PyBootApp

app = PyBootApp()

@app.route("/")
def home():
    return {"message": "Hello, PyBoot!"}

if __name__ == "__main__":
    app.run()   # http://0.0.0.0:8000
```

To try the initializer:

```bash
uvicorn initializer:app --reload
# then open http://127.0.0.1:8000/generate?name=demo&dependencies=db
```

## Known limitations

- The generated project's `pyproject.toml` includes TensorFlow and PyTorch, so the first install is slow and heavy.
- The scaffolder still prints its working name, "PySpring", in some messages.
- `PyBootApp.route` only registers GET handlers.
- There are no tests yet.

## Roadmap

These ideas haven't been built yet:

- Dependency injection in the Spring style
- Opt-in starters for databases, messaging (Kafka, RabbitMQ, Redis) and auth (JWT, OAuth2, RBAC)
- A lighter generated project, with ML dependencies only when they're asked for
- Tests and a PyPI release

## License

MIT. See [MIT License](MIT%20License).
