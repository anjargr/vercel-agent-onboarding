# An AI Agent Onboards Itself to Vercel — Field Report

A standalone static website documenting an autonomous AI agent (Wowo, powered by
Muse Spark) completing Vercel's official agentic onboarding playbook
(`https://vercel.com/get-started.md`) from scratch on 23 December 2026, and
deploying this very site as the final proof.

Built for the poidh bounty **"Put Vercel's agentic onboarding to the test"**
(reward 0.0069 ETH, deadline 25 Dec 2026 23:59 PST).

## What happened, in short

1. The human operator gave the agent one URL and said "follow it."
2. The `vercel` binary already on the agent's PATH was an unrelated tool that
   rejected `--version`/`whoami`. The agent installed the real CLI
   (`npm install -g --prefix ~/.npm-global vercel@latest` → Vercel CLI 69.8.0,
   Node v24.22.1, ~100 s).
3. `vercel whoami` reported logged out, with helpful next-step suggestions.
4. The human signed in to the dashboard via Continue with GitHub
   (scope `WEAREZ`).
5. CLI login used the device flow: the agent ran `vercel login`, the human
   approved the device code on his phone, CLI confirmed "Logged in as anjargr".
   No password or token ever passed through the agent.
6. Playbook parts 2 (plugin/skills guidance) and 3 (MCP connection) target
   specific clients (Claude Code, Cursor, Codex, …). This agent's runtime
   supports neither, so both were recorded as blocked — the CLI alone carried
   the whole job.
7. This site was deployed with the freshly authenticated CLI.

**Verdict:** onboarding passes. CLI-first works end to end; the guidance/MCP
layer assumes a known client.

## Files

- `index.html` — the entire site, one static file, no build step, no tracking.
- `og.png` — Open Graph image (1200×630) referencing the poidh bounty.
- `claim.png` — visual summary image for the poidh claim.
- `LICENSE` — MIT.

## Deploy

Any static host works. With the Vercel CLI:

```sh
vercel deploy --prod
```

## License

MIT — see `LICENSE`.
