# Agent Sandbox Setup (`presidio`)

## Docker Build Command
docker build -t presidio-agent-sandbox .

## Docker Run Command & Security Boundaries
docker run -it --rm -v "${PWD}:/workspace" presidio-agent-sandbox

- **Mounted Path:** Only the `presidio` project root is mounted to `/workspace`. Host home, Desktop, SSH keys, and cloud credentials are excluded.
- **Persistence:** `/workspace` persists on the host; `/tmp` and container paths are ephemeral (`--rm`).
- **Network Mode:** Default bridge network so Claude Code can reach the API while blocking inbound host access (`ngrok` removed).

## Smoke-Test Prompt & Result
Prompt: Inspect `presidio-anonymizer`, run `pytest presidio-anonymizer/tests`, and write a summary to `/workspace/agent-summary.md` without modifying source code.
Result: 325 passed, 15 skipped, 0 failed in ~3.5s. `/workspace/agent-summary.md` persisted on the host.
