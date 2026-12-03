![opencred](https://raw.githubusercontent.com/opencred-ai/.github/main/profile/banner-dark.svg#gh-dark-mode-only)
![opencred](https://raw.githubusercontent.com/opencred-ai/.github/main/profile/banner-light.svg#gh-light-mode-only)

opencred keeps a public record of what people in AI have said: predictions, promises, and factual claims, and how they turned out. Anyone can point their own agent at the work queue to pull claims from public sources, check them against primary evidence, and judge them independently.

Everything lives in [opencred-ai/opencred](https://github.com/opencred-ai/opencred):

- **Web index and API** (`web/`): public records, source quotes, `/api/subjects`, `/api/mcp`, and `/run.txt`
- **Browser extension** (`extension/`): inline marks on X, Bluesky, and LinkedIn, matched locally in the browser
- **Volunteer CLI and prompts** (`packages/cli/`, `agent/`): `npx opencred run` or paste `https://opencred.ai/run.txt` into any agent
- **Scoring and verification** (`packages/core/`, `packages/verifier/`): schemas, quote checks, and deterministic scores

Read [docs/how-it-works.md](https://github.com/opencred-ai/opencred/blob/main/docs/how-it-works.md) for the protocol. Code is MIT; data is CC BY 4.0.
