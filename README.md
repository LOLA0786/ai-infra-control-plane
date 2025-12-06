# AI Infra Control Plane (v0)

This is a minimal API layer for an **AI Infrastructure Control Plane**.

It is designed to eventually manage:

- Kubernetes / GPU clusters
- LLM endpoints (e.g. privatevault.ai, self-hosted vLLM)
- Cost estimates and usage tracking
- Health and observability

Right now it's a **clean, extendable FastAPI skeleton** with:

- `/health` – basic health check
- `/clusters` – CRUD-style endpoints for AI clusters (in-memory)
- `/llm-endpoints` – register and list LLM endpoints (in-memory)
- `/costs/simulate` – fake cost simulation placeholder

## Quickstart

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt

uvicorn app.main:app --reload
docker build -t ai-infra-control-plane .
docker run -p 8000:8000 ai-infra-control-plane

---

### `.gitignore`

```gitignore
# Python
__pycache__/
*.py[cod]
*.pyo
*.pyd
*.sqlite3

# Envs
.venv/
env/
venv/

# IDE
.vscode/
.idea/
*.swp
*.swo

# Byte-compiled
*.egg-info/
dist/
build/
fastapi
uvicorn[standard]
pydantic
pydantic-settings
httpx
# empty for now – just to make it a package
from pydantic_settings import BaseSettings


class Settings(BaseSettings):
    app_name: str = "AI Infra Control Plane"
    environment: str = "local"

    # future: wire to privatevault.ai
    privatevault_api_url: str | None = None
    privatevault_api_key: str | None = None

    class Config:
        env_file = ".env"


settings = Settings()
from .config import settings


def get_settings():
    return settings
