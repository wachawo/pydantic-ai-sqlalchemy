# pydantic-ai-sqlalchemy

Alias for [pydantic-ai-sql](https://github.com/wachawo/pydantic-ai-sql). This project is included in [pydantic-ai-toolbox](https://github.com/wachawo/pydantic-ai-toolbox/blob/main/docs/SQL.md).

## Install

```bash
pip install "pydantic-ai-toolbox[sql]"
```

## Usage

```python
from pydantic_ai import Agent
from pydantic_ai_toolbox import SQLToolset

db = SQLToolset(
    dsn="postgresql://user:pwd@localhost/app",
    read_only=True,
    max_rows=1_000,
)

agent = Agent("openai:gpt-4o", toolsets=[db])
agent.run_sync("List every table in the database.")
```

Bind parameters with named `:name` placeholders and pass values via the `params` dict (SQLAlchemy `text()` style). `read_only=True` rejects mutating statements; set `read_only=False` to enable `execute()`.

Full reference and a runnable example: [SQL.md](https://github.com/wachawo/pydantic-ai-toolbox/blob/main/docs/SQL.md).
