# AgentCore deployment templates

> **This is sample code, for non-production usage. You should work with your security and legal teams to meet your organizational security, regulatory and compliance requirements before deployment.**

These templates show how to deploy a Strands A2A specialist and a LangGraph A2A coordinator behind Amazon Bedrock AgentCore Runtime `AWS_IAM` boundaries. They are not a production deployment blueprint.

## Prerequisites

- A dedicated non-production AWS account with credentials that can deploy AgentCore Runtime resources.
- Python **3.13** and [uv](https://docs.astral.sh/uv/). The templates configure the matching `PYTHON_3_13` AgentCore Runtime.
- Node.js 20 or later and the AgentCore CLI. The templates were validated with `@aws/agentcore` version `0.31.1`.
- Model access for the selected Bedrock model or inference profile. The templates default to `global.anthropic.claude-sonnet-5`.
- A Region supported by both [AgentCore Runtime](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/agentcore-regions.html) and the selected Bedrock inference profile. The global inference profile can route inference outside the Region where the request originated; use a regional or geographic profile when residency requirements apply.
- IAM permissions to deploy the runtime and create or attach a reviewed execution role.

## Create the two projects

```zsh
# Strands specialist
agentcore create \
  --project-name A2AStrandsSpecialist \
  --name a2a_strands_specialist \
  --language Python \
  --framework Strands \
  --model-provider Bedrock \
  --memory none \
  --protocol A2A

# LangGraph coordinator
agentcore create \
  --project-name A2ALangGraphCoordinator \
  --name a2a_langgraph_coordinator \
  --language Python \
  --framework LangChain_LangGraph \
  --model-provider Bedrock \
  --memory none \
  --protocol A2A
```

Copy the matching `app/` template into each CLI-created project.

## Configure a local deployment target

Copy `aws-targets.example.json` to `agentcore/aws-targets.json` in each generated project. Replace the placeholder values with your own dedicated non-production account and supported Region. Do not commit the real target file.

## IAM least privilege

Do not rely on the role created by the AgentCore CLI. By default, that role can permit model invocation for all foundation models and inference profiles in the account. IAM permissions accumulate, so attaching the scoped coordinator policy below does **not** remove any existing broad grant.

Create or supply a reviewed least-privilege execution role for **each** runtime. When registering a runtime, use the AgentCore CLI `--role-arn` option with the appropriate reviewed role. Alternatively, run `agentcore build`, inspect `agentcore/cdk/cdk.out/`, and remove or narrow the CLI-generated model-invocation permissions before deployment. Review both roles separately:

- The **coordinator** role needs only the configured specialist runtime and endpoint, plus its configured Bedrock inference profile and required foundation-model resources.
- The **specialist** role needs only its configured Bedrock inference profile and required foundation-model resources. It does not need permission to invoke the coordinator.

The coordinator policy starts from [`policies/coordinator-runtime-invoke-policy.json`](policies/coordinator-runtime-invoke-policy.json). Replace its five placeholders locally and attach the reviewed result to the coordinator execution role:

- `${AWS_REGION}`
- `${AWS_ACCOUNT_ID}`
- `${SPECIALIST_RUNTIME_ID}`
- `${BEDROCK_INFERENCE_PROFILE_ID}`
- `${BEDROCK_FOUNDATION_MODEL_ID}`

For a global cross-Region inference profile, the policy scopes both Bedrock invoke actions to three resources: the configured inference-profile ARN, the configured source-Region foundation-model ARN, and the configured regionless global foundation-model ARN. The inference-profile statement requires `aws:RequestedRegion=${AWS_REGION}`. Each foundation-model statement requires the configured `bedrock:InferenceProfileArn`; the source-Region model also requires `aws:RequestedRegion=${AWS_REGION}`, while the global model requires `aws:RequestedRegion=unspecified`.

Before deployment, render this account-free template locally with your real identifiers, then run IAM Access Analyzer against the rendered policy:

```zsh
aws accessanalyzer validate-policy \
  --policy-type IDENTITY_POLICY \
  --policy-document file://coordinator-runtime-invoke-policy.json
```

Keep the resulting validation evidence in the deployment or Guardian review record, not in this public repository. A regional or geographic profile requires a separately reviewed least-privilege policy; do not copy the global-profile clauses unchanged. Structural validation does not prove that a deployed role is authorized to invoke the selected model or profile.

Resolve any `ERROR` or `SECURITY_WARNING` findings before deployment. Also review generated AgentCore CLI roles and synthesized CDK templates; do not assume generated roles are least privilege for your workload.

## Deploy order

1. Deploy the Strands specialist.
2. Record its runtime ARN in local deployment configuration.
3. Set `REMOTE_SPECIALIST_RUNTIME_ARN` for the LangGraph coordinator from that local configuration.
4. Attach the reviewed, scoped coordinator policy.
5. Deploy the LangGraph coordinator.
6. Invoke the coordinator with SigV4 and confirm the remote A2A task completes.

## Cost

You can incur charges for AgentCore Runtime usage, Amazon Bedrock inference, CloudWatch logs, and any resources created by the AgentCore CLI or CDK. Review current [AgentCore pricing](https://aws.amazon.com/bedrock/agentcore/pricing/) and [Amazon Bedrock pricing](https://aws.amazon.com/bedrock/pricing/) before deployment. The global inference profile may route inference to another Region.

## Cleanup

Run cleanup separately from **each** dedicated non-production project folder:

```zsh
# In the A2AStrandsSpecialist project folder
agentcore remove all
agentcore deploy --target default

# In the A2ALangGraphCoordinator project folder
agentcore remove all
agentcore deploy --target default
```

For each project, review the deployment change set before applying it and confirm its managed runtimes are gone after deployment. Then check the target account for retained CloudWatch log groups, deployment build artifacts, manually created IAM roles, and any external artifacts referenced by the project. Delete only retained resources belonging to this dedicated non-production sample through your organization’s approved process. Keep shared CDK bootstrap resources because they can be used by other projects.

Cleanup removes resources tracked by each AgentCore project on its next deployment, including its runtimes and CLI-managed execution roles or logging resources. It does not remove shared CDK bootstrap resources, manually created IAM roles, separately created log groups, or external artifacts.

## Security notes

- The templates set `authorizerType` to `AWS_IAM` for managed A2A endpoints.
- Use SigV4 for service-to-service invocation and scope permissions to specific runtime and endpoint ARNs.
- Do not expose local development servers beyond loopback.
- Do not store credentials, real account IDs, runtime ARNs, or deployment target files in source control.
- Validate caller input before passing it to an agent framework, including any structured message history.
- Do not send sensitive, personal, or customer data in prompts. Before managed deployment, configure access control and retention for runtime logs and traces.
- Before sharing a managed endpoint with other callers, configure an AWS Budgets alert and appropriate runtime invocation, concurrency, and request-size limits.
- Update `aws-opentelemetry-distro` when a release that includes `opentelemetry-api` 1.45.2 or later is available.
