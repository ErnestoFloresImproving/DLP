# Project instructions

## General Information
- **Stack:** Python, Docker, SQL.
- **Architecture:** Layers (Controler -> Service -> Repository).

## Python Standards
- **Style Guide:** Follow PEP 8 rigorously.
- **Typing:** Use type hints in all function signatures.
- **Async:** Prefer `asyncio` for I/O-intensive operations.
- **Tests:** Write tests using `pytest`. Tests should be in the `/tests` folder.
- **Structure:** Follow the `src/` layout to avoid accidental import problems.

## Development Commands

### Configuration and Dependencies
- **Install dependencies:** `pip install -r requirements.txt`
- **Configure environment:** `python -m venv .venv && source .venv/bin/activate`
- **Update tools:** `pip install --upgrade pip ruff pytest mypy`

### Execution and Servers
- **Run application:** `python main.py`
- **API server (FastAPI/Uvicorn):** `uvicorn app.main:app --reload`
- **Specific script:** `python -m src.scripts.script_name`

### Code Quality (Lint & Format)
- **General check (Ruff):** `ruff check .`
- **Auto-formatting (Ruff):** `ruff format .`
- **Type validation:** `mypy .`
- **Deep cleanup:** `ruff check --fix . && ruff format .`

### Testing
- **Run all tests:** `pytest`
- **Testing with coverage:** `pytest --cov=src`
- **Run specific test:** `pytest tests/test_file.py::test_function_name`
- **Debug mode (fast failure):** `pytest -x --ff`

## File Organization
- `app/`: Application root directory.
- `tests/`: Definition of tests performed divided type.
- `alembic/`: Versions control.
- `External Libraries/`: Libraries from third party vendors.