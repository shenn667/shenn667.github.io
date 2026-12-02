# shenn667.github.io — staging

Static site for `https://shenn667.github.io/` (repo `shenn667/shenn667.github.io`).

Status 2026-12-02: published to GitHub (`shenn667/shenn667.github.io`, branch
`main`) and served from the repository root by GitHub Pages. Pages showcase the
current PyPI releases: `agent-context-bridge v0.4.0`, `cited-rag v0.2.0`,
`llm-eval-ci v0.2.0`, `claude-verified-agent v0.2.0`, `secops-brain-rag v0.1.0`;
the 52-question SQE eval was measured on cited-rag v0.1.0 and remains identical
on v0.1.1.

## Content

- `index.html` — home, links to `/eval/`
- `eval/index.html` — SQE eval page for cited-rag (baseline v0.1.0, PyPI v0.1.1 at time of writing)
  (protocol, Recall@5=1.00, MRR=0.93, correct-refusal 12/12, n=52,
  gates C1–C6, honest limitations, artifact links).
- No build step, no tracker, plain static HTML (Pages-ready).

## Links state

| Link | URL | State |
|---|---|---|
| PyPI agent-context-bridge | https://pypi.org/project/agent-context-bridge/ | live (v0.4.0) |
| PyPI cited-rag | https://pypi.org/project/cited-rag/ | live (v0.2.0) |
| PyPI llm-eval-ci | https://pypi.org/project/llm-eval-ci/ | live (v0.2.0) |
| PyPI claude-verified-agent | https://pypi.org/project/claude-verified-agent/ | live (v0.2.0) |
| PyPI secops-brain-rag | https://pypi.org/project/secops-brain-rag/ | live (v0.1.0) |
| GitHub cited-rag | https://github.com/shenn667/cited-rag | live |
| HF dataset | https://huggingface.co/datasets/SHENNN667/cited-rag-golden-52 | live (HTTP 200) |
| dev.to | https://dev.to/shenn667/zero-dependency-verified-agents-cited-or-refused-gated-in-ci-3fnh | live (HTTP 200, 2026-11-18) |
| Glama Registry | https://glama.ai/mcp/servers/shenn667/agent-context-bridge | live (HTTP 200); MCP context pillar, not cited-rag itself |

## Publish (done)

```bash
git remote add origin git@github.com:shenn667/shenn667.github.io.git
git push -u origin main
# Settings → Pages → Deploy from branch → main → / (root)
# https://shenn667.github.io/ and https://shenn667.github.io/eval/
```

## Verify locally

```bash
python3 -m http.server 8000
# open http://localhost:8000/ and http://localhost:8000/eval/
```
