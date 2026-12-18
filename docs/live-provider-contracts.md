# Nightly live provider contracts

The `nightly-live-contracts.yml` workflow runs daily at 02:17 UTC on the
default branch. It never runs for pull requests. Each provider is tested with
its minimum supported client version and the latest published version.

## Required repository Actions secrets

Add these under **Settings → Secrets and variables → Actions → Secrets**:

| Secret | Provider |
|---|---|
| `ANTHROPIC_API_KEY` | Anthropic |
| `OPENAI_API_KEY` | OpenAI |
| `NVIDIA_API_KEY` | NVIDIA NIM |
| `LITELLM_API_KEY` | LiteLLM |

A matrix entry is skipped when its corresponding secret is not configured.
Configure all four secrets to exercise every provider nightly. The LiteLLM
key is passed to the configured LiteLLM model/provider; it may be the
underlying provider's key.

## Optional repository Actions variables

Add these under **Settings → Secrets and variables → Actions → Variables**
when the default models or endpoints are not appropriate for your account:

| Variable | Default |
|---|---|
| `ANTHROPIC_CONTRACT_MODEL` | `claude-haiku-4-5` |
| `OPENAI_CONTRACT_MODEL` | `gpt-4o-mini` |
| `NIM_CONTRACT_MODEL` | `meta/llama-3.1-8b-instruct` |
| `NIM_BASE_URL` | `https://integrate.api.nvidia.com/v1` |
| `LITELLM_CONTRACT_MODEL` | `openai/gpt-4o-mini` |
| `LITELLM_API_BASE` | unset |

## Cost and safety

Each matrix job makes one real provider request with a 16-token output limit,
retries disabled, and a 30-second client timeout. The test uses a short,
fixed prompt. The AgentReplay exporter is redirected to an in-memory HTTP
transport, so these tests do not need an AgentReplay hosted-service key and
never send test traces to the hosted ingest API.

After recording the real response, the test enters strict replay mode and
repeats the exact request. It verifies that the recorded call is consumed by
replay. The replay path should not contact the provider.

If any configured provider/version job fails, the workflow creates one open
issue titled **Nightly live provider contract tests failed**. Later failures
add a comment to that issue instead of opening duplicates. Close the issue
after the failure is resolved; a future failure can then create a new one.
