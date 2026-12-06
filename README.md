# Microsoft Foundry Hosted Agents

Samples and a hands-on lab for building hosted agents with Microsoft Agent Framework and the Microsoft Foundry Responses protocol.

## Lab

For an end-to-end walkthrough, follow [Lab: Building and Deploying Foundry Hosted Agents](Lab-Foundry-Build-and-Deploy-Hosted-Agents.md).

## Samples

### Basic hosted agent

[Single-Agent/](Single-Agent/) contains an executive-summary agent that converts technical or operational issues into concise summaries for executives.

- [Setup and usage](Single-Agent/README.md)
- [Agent implementation](Single-Agent/src/agent-framework-agent-basic-responses/main.py)
- [Azure deployment configuration](Single-Agent/azure.yaml)

### Multi-agent resume analyzer

[Multiagent/](Multiagent/) contains a four-stage workflow that:

1. Parses the resume.
2. Extracts job-description requirements.
3. Scores the candidate's fit.
4. Uses the Microsoft Learn MCP tool to create an upskilling roadmap.

- [Setup and usage](Multiagent/README.md)
- [Workflow implementation](Multiagent/src/agent-framework-workflows-responses/main.py)
- [Azure deployment configuration](Multiagent/azure.yaml)

## Prerequisites

- Python 3.13 or later
- [`uv`](https://docs.astral.sh/uv/getting-started/installation/)
- Azure Developer CLI (`azd`) 1.27.1 or later
- Microsoft Foundry Toolkit for VS Code
- An authenticated Azure CLI session
- Access to a Microsoft Foundry project with a compatible model deployment

## Local setup

Run commands from each sample directory:

```bash
cd Single-Agent/src/agent-framework-agent-basic-responses
uv sync --frozen
```

Or:

```bash
cd Multiagent/src/agent-framework-workflows-responses
uv sync --frozen
```

Create a local `.env` file in the sample's `src/agent-framework-*` directory with:

```dotenv
FOUNDRY_PROJECT_ENDPOINT=<your-foundry-project-endpoint>
AZURE_AI_MODEL_DEPLOYMENT_NAME=<your-model-deployment-name>
```

Do not add `.env` files to Git. They are ignored and should remain local.

## Run with Azure Developer CLI

From the `Single-Agent` or `Multiagent` directory:

```bash
azd auth login
azd provision
azd deploy
```

## Deploy in VS Code

1. Open the sample directory in VS Code.
2. Select the `.venv` created by `uv` as the Python interpreter.
3. Run **Foundry Toolkit: Deploy Hosted Agent**.
4. Confirm the project, service, agent name, protocol, and CPU/memory settings.

## Repository layout

```text
Lab-Foundry-Build-and-Deploy-Hosted-Agents.md
Single-Agent/
  src/agent-framework-agent-basic-responses/
  azure.yaml
  README.md
Multiagent/
  src/agent-framework-workflows-responses/
  azure.yaml
  README.md
```