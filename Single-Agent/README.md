# Basic Hosted Agent (Responses Protocol)

A basic Microsoft Agent Framework agent hosted on Microsoft Foundry using the Responses protocol. It provides executive-friendly summaries of technical or operational incidents.

## Implementation

- [`main.py`](src/agent-framework-agent-basic-responses/main.py) loads the Foundry project configuration, creates the agent, and starts `ResponsesHostServer`.
- [`azure.yaml`](azure.yaml) defines the `gpt-5.4-mini` model deployment and hosted agent service.
- [`Dockerfile`](src/agent-framework-agent-basic-responses/Dockerfile) builds the Python 3.13 container.
- [`pyproject.toml`](src/agent-framework-agent-basic-responses/pyproject.toml) contains the locked project dependencies and Python 3.13 requirement.

## Prerequisites

- Python 3.13 or later
- [`uv`](https://docs.astral.sh/uv/getting-started/installation/)
- Azure CLI
- Azure Developer CLI 1.27.1 or later
- Microsoft Foundry Toolkit for VS Code

## Configure locally

Create `src/agent-framework-agent-basic-responses/.env`:

```dotenv
FOUNDRY_PROJECT_ENDPOINT=<your-foundry-project-endpoint>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-5.4-mini
```

Do not add or commit `.env`. It is ignored by Git.

## Run locally

```bash
cd src/agent-framework-agent-basic-responses
uv sync --frozen
uv run --no-sync python main.py
```

The agent listens on `http://localhost:8088`. Open the Foundry Toolkit Agent Inspector from VS Code to test it.

## Deploy with Azure Developer CLI

From the `Single-Agent` directory:

```bash
azd auth login
azd provision
azd deploy
```

## Deploy with VS Code

1. Open the `Single-Agent` directory in VS Code.
2. Run **Python: Select Interpreter** and select the `.venv` in `src/agent-framework-agent-basic-responses`.
3. Run **Foundry Toolkit: Deploy Hosted Agent**.
4. Complete Foundry project setup if prompted.
5. Review the `executive-summary-report` service and deploy it.
