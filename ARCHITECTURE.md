# Architecture

## Current prototype

The current implementation is an n8n Community Edition workflow that coordinates Slack and a self-hosted Ollama model. n8n handles event routing, thread retrieval, prompt construction, severity branching, and posting responses. Ollama runs the `llama3.2:latest` model for both the initial clarification and the later assessment.

```mermaid
flowchart LR
    Reporter -->|incident message + :ticket: reaction| Slack
    Slack -->|event| N8N[n8n Community Edition]
    N8N -->|retrieve report and thread| Slack
    N8N -->|initial assessment + questions| Ollama[Self-hosted Ollama]
    Ollama --> N8N
    N8N -->|questions in incident thread| Slack
    Reporter -->|impact details in thread| Slack
    Slack -->|reply event and thread context| N8N
    N8N -->|final severity and action plan| Ollama
    Ollama --> N8N
    N8N -->|standard result or HIGH alert| Slack
```

### Main components

- **Slack:** Receives incident reports and the `:ticket:` reaction used to start triage. The workflow reads the report and its replies, asks the reporter for impact details, and posts the outcome back to the thread.
- **n8n Community Edition:** Self-hosted workflow orchestration. The Slack trigger starts the workflow; Slack API requests retrieve thread context; filters prevent bot/non-thread replies and already-triaged conversations from starting another final assessment; an IF branch selects the HIGH-severity alert or standard triage response.
- **Ollama:** Hosts the local `llama3.2:latest` model used to draft clarifying questions and a final summary containing impact and an engineering action plan.
- **Jira:** Not part of the current implementation. Creating a focused Jira issue from the confirmed impact and triage outcome is a possible next step.

### Data flow and trust boundaries

Incident text is sent from Slack to the n8n workflow and then to the configured Ollama service for inference. Running Ollama locally can keep model inference within infrastructure you control, but it does not by itself mean that no incident data leaves the organization: Slack is an external service, and actual data handling depends on where n8n runs, how Ollama is hosted, and how integrations and network access are configured.

The workflow export does not contain credential secret values. Each deployment must configure its own Slack and Ollama credentials and select the intended Slack channel. Treat incident reports and historical incident records as sensitive; apply appropriate access controls, retention, and review.

## Potential extensions

These are architectural directions, not features currently implemented in the workflow:

- **Incident knowledge and RCA support:** Curate past incidents, confirmed root causes, and runbooks as an approved knowledge source. A self-hosted model could be adapted to organization-specific information, while a retrieval-augmented generation (RAG) layer could fetch relevant evidence at triage time. Potential causes should be recorded as hypotheses until confirmed by responders.
- **Alternative classification:** Use explicit rules or a deterministic decision model for known severity signals and policy thresholds. A generative model may still help gather missing context or summarize evidence, with the classification approach validated against incident policy and historical cases.
- **Jira integration:** Create and update engineering tickets with confirmed impact, a concise summary, severity, and links to the Slack conversation.
- **Additional communication channels:** Add channel adapters such as Google Chat while preserving a consistent incident record and triage process.
- **External client communications:** Prepare status updates for clients from verified information and require authorized human approval before sending.
- **Public LLM and RAG deployments:** A public-facing model could be used behind retrieval and other controls where permitted by organizational security and data-handling requirements. Review what data is sent to the model provider and prevent internal-only information from reaching external audiences.
