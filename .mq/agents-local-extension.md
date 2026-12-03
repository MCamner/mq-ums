## Local Extension

Repo-local additions for `mq-ums`, layered on the canonical MQ contract above.
They add; they do not replace. Source: `.mq/agents-local-extension.md`.
Regenerate with:

```bash
python3 "$MQ_OBSIDIAN_DIR"/scripts/generate-agents-md.py --repo mq-ums \
  --extension .mq/agents-local-extension.md --out AGENTS.md
```

### Tests And Gates

Run from the repo root after `npm install`:

```bash
npm test
node server/src/validate-config.js
python3 tools/validate-command-contracts.py
./scripts/check-skills.sh
./release-check.sh
```
