# pr0ta-tools marketplace (legacy)

This marketplace now resolves the `pr0ta` plugin from the canonical, automatically
synced repository **https://github.com/jeffamerican/pr0ta-agent** (subdirectory
`claude/`). The former source, `jeffamerican/pr0ta-plugin`, is archived.

If you added this marketplace earlier, refresh and update:

```text
/plugin marketplace update pr0ta-tools
/plugin update pr0ta@pr0ta-tools
```

New installs should add the canonical marketplace directly:

```text
/plugin marketplace add jeffamerican/pr0ta-agent
/plugin install pr0ta@pr0ta
```

Downloads for Claude Desktop, Codex and other assistants:
https://www.protafilmmaker.com/downloads/skills/
