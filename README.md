# Run Kit in GitHub Actions

Run a [Kit](https://github.com/speakeasy-api/kit) prompt in your checkout and use the answer in later steps. This composite action supports API keys and GitHub OIDC for inference and MCP servers.

## Summarize a project

To summarize a checkout, save a Gemini API key as the `GEMINI_API_KEY` repository secret and add this workflow to `.github/workflows/summary.yml`:

```yaml
name: Summarize project
on: workflow_dispatch
permissions:
  contents: read
jobs:
  summary:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
        with:
          persist-credentials: false
      - uses: speakeasy-api/kit-action@v1.1.0
        id: kit
        env:
          GEMINI_API_KEY: ${{ secrets.GEMINI_API_KEY }}
        with:
          provider: gemini
          model: gemini-2.5-pro
          prompt: |
            Summarize this project's architecture in five bullets.
            Include file paths. Do not edit files.
      - name: Add the answer to the job summary
        env:
          ANSWER: ${{ steps.kit.outputs.response-file }}
        run: cat "$ANSWER" >> "$GITHUB_STEP_SUMMARY"
```

Kit can run commands and edit files with the job's access. Use trusted checkouts and prompts. For short answers, pass `steps.kit.outputs.response` through `env`. For large answers or unknown lengths, read `response-file` later in the same job to avoid environment size limits. Both omit the session ID. The step fails if Kit exits unsuccessfully or returns an empty answer.

- **Provider:** Use `anthropic` with `ANTHROPIC_API_KEY`, `gemini` with `GEMINI_API_KEY`, or `openrouter` with `OPENROUTER_API_KEY`. Choose a model for that provider.
- **Reasoning effort:** Set `reasoning-effort: medium` or another value your model supports. The action passes it to `kit prompt --reasoning-effort`. Omit the input to keep the CLI default.
- **Speakeasy OIDC:** Configure your workload to trust the GitHub job, grant `id-token: write`, and select `speakeasy`. Set `SPEAKEASY_WORKLOAD_ISSUER` (also the OIDC audience), `SPEAKEASY_INFERENCE_URL` (chat completions endpoint), and `SPEAKEASY_PROJECT_ID` (UUID) in the step's `env`. The runner needs `jq` and `curl`.
- **Project:** Set `root` for a subdirectory and `mcp-config` for an MCP JSON file. Both paths resolve from the workspace. Each invocation uses a temporary home.

## Choose the Kit executable

The action revision and the [Kit CLI](https://github.com/speakeasy-api/kit/releases) version are independent. Pin the action with `uses: speakeasy-api/kit-action@<commit-sha>` and the CLI separately with `version: v0.3.10`. By default the action installs the latest checksum-verified release on Linux x64/Arm64 or macOS Arm64. Set `kit-path` to use an existing executable instead. The action requires Bash and Python 3. GitHub OIDC requires Kit v0.3.2 or later, whether installed with `version` or supplied through `kit-path`.

To test a build from your workflow, pass the path to its executable. This skips release lookup and installation, even when `version` is set. A missing or non-executable file fails the step. Use an absolute path or a path relative to the workspace.

```yaml
- uses: speakeasy-api/kit-action@v1.1.0
  env:
    GEMINI_API_KEY: ${{ secrets.GEMINI_API_KEY }}
  with:
    kit-path: ./dist/kit
    provider: gemini
    model: gemini-2.5-pro
    prompt: Summarize this checkout in one sentence.
```

## Authenticate MCP servers with GitHub OIDC

Grant the job `contents: read` and `id-token: write`. Configure the authorization server to trust this GitHub workload and allow access to each MCP resource. Kit and its tools inherit the job’s OIDC request credentials and can request tokens for other audiences. Use trusted MCP servers and restrict the job identity’s access to the resources it needs.

For example, use Gemini for inference and GitHub OIDC for an MCP server:

```yaml
- uses: speakeasy-api/kit-action@v1.1.0
  env:
    GEMINI_API_KEY: ${{ secrets.GEMINI_API_KEY }}
    SPEAKEASY_WORKLOAD_ISSUER: ${{ vars.SPEAKEASY_WORKLOAD_ISSUER }}
  with:
    provider: gemini
    model: gemini-2.5-pro
    prompt: Use the docs MCP server to summarize the installation guide.
    mcp-servers: |
      {
        "docs": {
          "url": "https://ai.speakeasy.com/mcp/docs",
          "auth": "github-oidc"
        }
      }
```

Replace the example URL with your HTTPS MCP endpoint. All `github-oidc` servers share `SPEAKEASY_WORKLOAD_ISSUER` as the exact GitHub audience. The issuer must support the JWT bearer grant (RFC 7523) at `<issuer>/token`. Kit requests a fresh assertion for every exchange, including renewals, with the server URL as the resource. The runner needs `curl` and `jq`. Only Speakeasy inference also needs the project ID and inference URL.

`mcp-servers` accepts a JSON object keyed by server name. Omit `auth` for public servers. For different issuers, token endpoints, grants, or transports, use [`mcp-config`](https://kitagent.dev/docs/mcp/) instead. Supply only one of these inputs.
