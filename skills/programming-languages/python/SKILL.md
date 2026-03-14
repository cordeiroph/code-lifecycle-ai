# Python Skill

## Test Runner

```
pytest
```

## BDD Framework

`pytest-bdd` — Gherkin scenarios parsed and run inside pytest

## File Naming Conventions

| Artifact | Pattern |
|---|---|
| Unit test | `test_*.py` |
| Integration test | `test_*_integration.py` |
| BDD feature file | `*.feature` |
| Step definitions | `test_*_steps.py` |

## Assertion Style

```python
assert actual == expected                          # primitive equality
assert actual is None
assert actual is not None
with pytest.raises(ValueError):                    # exception assertion
    some_function()
```

## Mocking

```python
from unittest.mock import MagicMock, patch, call

mock = MagicMock()
mock.method.return_value = "value"

with patch("module.ClassName") as mock_class:
    ...
```

## context7 Library IDs

| Library | context7 ID | Notes |
|---|---|---|
| Python | `/python/cpython` | Standard library reference |
| pytest | `/pytest-dev/pytest` | Test runner, fixtures, assertions |
| pytest-bdd | `/pytest-dev/pytest-bdd` | Gherkin BDD for pytest |
| FastAPI | `/tiangolo/fastapi` | Async web framework |
| SQLAlchemy | `/sqlalchemy/sqlalchemy` | ORM and database toolkit |
| Pydantic | `/pydantic/pydantic` | Data validation and settings |
| aiohttp | `/aio-libs/aiohttp` | Async HTTP client/server |
