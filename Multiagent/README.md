# Multi-Agent Resume Analyzer (Responses Protocol)

A Microsoft Agent Framework workflow hosted on Microsoft Foundry using the Responses protocol. It analyzes a resume against a job description and produces an evidence-based fit score and personalized learning roadmap.

## Implementation

The [`main.py`](src/agent-framework-workflows-responses/main.py) workflow contains four specialized agents:

1. **Resume Parser** creates a structured candidate profile and preserves the job description.
2. **Job Description Agent** extracts requirements and relays the parsed resume.
3. **Matching Agent** compares evidence, calculates a fit score, and identifies gaps.
4. **Gap Analyzer** creates a learning roadmap and calls the Microsoft Learn MCP tool for official resources.

Deployment settings are in [`azure.yaml`](azure.yaml). The hosted service uses `gpt-5.4-mini` and the Responses protocol.

## Prerequisites

- Python 3.13 or later
- [`uv`](https://docs.astral.sh/uv/getting-started/installation/)
- Azure CLI
- Azure Developer CLI 1.27.1 or later
- Microsoft Foundry Toolkit for VS Code

## Configure locally

Create `src/agent-framework-workflows-responses/.env`:

```dotenv
FOUNDRY_PROJECT_ENDPOINT=<your-foundry-project-endpoint>
AZURE_AI_MODEL_DEPLOYMENT_NAME=gpt-5.4-mini
MICROSOFT_LEARN_MCP_ENDPOINT=https://learn.microsoft.com/api/mcp
```

Do not add or commit `.env`. It is ignored by Git.

## Run locally

```bash
cd src/agent-framework-workflows-responses
uv sync --frozen
uv run --no-sync python main.py
```

The agent listens on `http://localhost:8088`. Open the Foundry Toolkit Agent Inspector from VS Code to test it.

## Deploy with Azure Developer CLI

From the `Multiagent` directory:

```bash
azd auth login
azd provision
azd deploy
```

## Deploy with VS Code

1. Open the `Multiagent` directory in VS Code.
2. Run **Python: Select Interpreter** and select the `.venv` in `src/agent-framework-workflows-responses`.
3. Run **Foundry Toolkit: Deploy Hosted Agent**.
4. Complete Foundry project setup if prompted.
5. Review the `agent-framework-workflows-responses` service and deploy it.
