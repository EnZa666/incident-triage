# Human-in-the-Loop Incident Triage

This project explores a way to improve incident reports before they reach the incident-management and engineering teams. When an initial Slack report is vague, responders may not know how many people or services are affected, whether a workaround exists, or how urgent the issue is. That uncertainty can lead to unnecessary callouts and slow down the response to incidents that do need immediate attention.

The workflow asks the reporter for impact details in Slack, summarizes the thread, and routes the model's assessment back to the incident-management channel. This gives responders more context, but the current flow does not ask a responder to review or approve the final severity before routing.

## Example workflow

![n8n AI-assisted incident triage workflow; the diagram uses the original Human-in-the-Loop label](n8n_workflow.jpg)

The image above shows the n8n workflow represented by [`Incident Triage.json`](Incident%20Triage.json).
See [ARCHITECTURE.md](ARCHITECTURE.md) for the current component and data-flow design, plus possible extensions.

Although the diagram labels this as “Human-in-the-Loop,” the human role in this version is limited to the reporter answering clarification questions. The model then makes the final severity assessment, and a HIGH result automatically receives an `@here` alert. There is no responder approval gate, so this is more precisely described as **AI-assisted triage with reporter clarification**, not human-approved triage.

## How it works

1. **Start triage:** A `:ticket:` reaction on a Slack message in the configured incident-management channel starts the triage flow. The workflow retrieves the original report.
2. **Ask for impact details:** A self-hosted Ollama model drafts a preliminary assessment and asks the reporter three questions in the report's thread:
   - How many users or regions are affected?
   - When did the issue start, and was anything deployed recently?
   - Is there a workaround, or is the service completely down?
3. **Wait for a human reply:** A human reply in the thread triggers the follow-up flow. Bot messages and non-thread messages are filtered out.
4. **Review the thread:** The workflow fetches the conversation, skips threads that already contain a severity assessment, and asks the model to assess severity using the thread context. The prompt asks it to report the affected service, user count, start time, workaround status, and suggested engineering actions.
5. **Route the summary automatically:** The model's HIGH assessment is posted back to the thread with a high-severity alert and an `@here` mention. Other assessments are posted as standard triage results without that high-severity mention. A human responder does not approve this decision in the current flow.

## Intended Jira handoff

Creating a focused Jira issue was part of the idea: capture the reporter's impact details and the triage summary so engineering receives a useful, actionable ticket. **Jira is not connected in this workflow.** The current flow ends by posting a triage result in Slack; it does not create, update, or assign Jira issues.

## Possible extensions

The workflow is a starting point for a broader incident-management assistant. These are ideas for future development, not capabilities implemented in the current export:

- **Learn from incident history:** With a self-hosted model, an organization could use its historical incident reports, outcomes, and confirmed root-cause analyses (RCAs) to make future triage more relevant. Over time, the process could help capture and organize potential RCAs for human review. Historical records would need to be curated and access-controlled; model-generated causes should remain hypotheses until confirmed by responders.
- **Add retrieval-augmented generation (RAG):** A RAG system could retrieve relevant past incidents, runbooks, and known workarounds at triage time. This could also support a public-facing LLM, if organizational privacy, security, and data-handling requirements allow it. Retrieved evidence and its source should be visible to responders.
- **Use deterministic decision models where appropriate:** Rather than relying on a generative model to classify every message or determine severity, explicit rules or a decision model could classify known signals and apply agreed severity criteria. A language model could still help summarize context or ask follow-up questions. The choice should be validated against operational policy and real incident examples.
- **Connect Jira:** Create a focused Jira issue from the confirmed impact details, thread summary, and triage outcome, with appropriate ownership and links back to the conversation.
- **Support more communication channels:** Extend intake and status updates beyond Slack, including Google Chat, while keeping triage behavior and incident context consistent across channels.
- **Prepare external client updates:** Generate proposed client communications that explain the current status and why an issue was escalated. These messages should be based on verified facts, tailored to the audience, and approved by an authorized person before being sent.

## Implementation notes

- The workflow uses Slack events and messages for intake, clarification, and status updates.
- Both language-model steps use Ollama with `llama3.2:latest`. The workflow is designed to keep incident text within the self-hosted environment; this depends on configuring and operating the integrations as intended.
- The model's severity assessment and routing are automatic; they are not reviewed or approved by an incident responder in this workflow. The assessment is not a guarantee or a substitute for an incident team's severity policy. Add a responder review/approval step before escalation if human authorization is required.
- The public workflow export is inactive and uses placeholders for workspace-specific Slack channel and credential references. Configure the channel and Slack/Ollama credentials in your n8n instance before running it; the export contains no credential secret values.
