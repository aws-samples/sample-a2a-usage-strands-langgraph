# Cross-framework agent collaboration with A2A

> **This is sample code, for non-production usage. You should work with your security and legal teams to meet your organizational security, regulatory and compliance requirements before deployment.**

A sample pattern for connecting a **LangGraph coordinator** to a **Strands specialist** through the [Agent2Agent (A2A) protocol](https://a2a-protocol.org/).

The sample focuses on the collaboration boundary rather than framework internals. The two agents do not share prompts, tools, state, or source code. They collaborate through an AgentCard, task lifecycle events, a structured request for missing input, and named artifacts.

## Architecture

```text
Caller
  → LangGraph coordinator
      → AgentCard discovery
      → A2A task submission
          → Strands specialist
              → input-required
              → streamed artifacts
              → completed
```

## What this sample demonstrates

- Agent discovery through a remote AgentCard.
- A2A task lifecycle: submitted, working, `input-required`, and completed.
- Same-task continuation using the original task and context IDs.
- Named artifacts instead of a single opaque response.
- Framework independence: LangGraph coordinates; Strands specializes.
- Deterministic local rehearsal and optional Bedrock-backed Strands practice.
- Account-free AgentCore templates for deploying the same pattern with `AWS_IAM` authentication.

## Prerequisites

- Python **3.13**
- [uv](https://docs.astral.sh/uv/)
- For optional Bedrock mode: a dedicated non-production AWS account, configured credentials, and Claude Sonnet 5 model access
- For optional AgentCore templates: Node.js 20 or later, `@aws/agentcore` 0.31.1, and a Region supported by both [AgentCore Runtime](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agentcore-regions.html) and the chosen Bedrock inference profile

## Quick start

Install dependencies:

```zsh
uv sync
```

Start the Strands specialist in one terminal:

```zsh
uv run python talk/strands_analyst.py --model rehearsal
```

Run the LangGraph coordinator in another terminal:

```zsh
uv run python talk/langgraph_researcher.py \
  --prompt "Design a document retrieval architecture for a curated knowledge catalog."
```

The terminal shows the protocol flow directly:

```text
[discovery] fetching AgentCard
[task] submitting A2A task
[state] input-required
[resume] sending document profile on the same task and context
[artifact] architecture-rationale
[artifact] cdk-guidance
[artifact] decision-summary
[state] completed
```

## Optional local Bedrock mode

The local specialist can use Amazon Bedrock instead of deterministic rehearsal output:

```zsh
uv run python talk/strands_analyst.py --model bedrock
```

This mode uses `global.anthropic.claude-sonnet-5`, requires local AWS credentials and model access, and may incur inference charges. The global inference profile can route inference outside the request Region; use a regional or geographic profile where data residency requires it.

## AgentCore deployment templates

See [`agentcore/README.md`](agentcore/README.md) for non-production deployment prerequisites, an IAM policy template, cost guidance, and cleanup instructions.

## Cost and cleanup

The local deterministic rehearsal has no AWS charges. Optional Bedrock and AgentCore use can incur service, logging, and deployment-resource charges. Review the linked pricing guidance before deployment and use the cleanup steps in [`agentcore/README.md`](agentcore/README.md) when you are finished.

## Tests

```zsh
uv run python -m unittest discover -s tests -v
```

## Optional sample catalog

The sample catalog is synthetic example data for demonstrating a static tool call. It is not a live service, a recommendation engine, or an event schedule.

## Security

If you discover a potential security issue, follow the process in [CONTRIBUTING.md](CONTRIBUTING.md#security-issue-notifications). Do not create a public issue for a potential vulnerability.

## License

This project is licensed under the [MIT-0 License](LICENSE).
