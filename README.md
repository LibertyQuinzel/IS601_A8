# 📦 Project Setup

---

# IS601_A8

IS601_A8 is a simple calculator API built with FastAPI that provides basic arithmetic endpoints.
It includes unit, integration, and end-to-end tests to demonstrate testing at multiple levels.

Requirements
- Python 3.10+
- Git
- (Optional) Docker & docker-compose

Quick start (Linux)
1. Create and activate a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Run the app:

```bash
python main.py
```

4. Run tests:

```bash
pytest -q
```

Optional — Docker

Build and run with docker-compose if you prefer containers:

```bash
docker-compose up --build
```

Useful commands
- Install dependencies: `pip install -r requirements.txt`
- Run app: `python main.py`
- Run tests: `pytest`
- Build/run with Docker: `docker-compose up --build`

Notes
- This project includes unit, integration, and e2e tests under `tests/`.
- The `main.py` file is the project entrypoint used for local runs.

