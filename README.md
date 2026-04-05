# PR0TA Tools — Claude Code Marketplace

A Claude Code marketplace for the [PR0TA](https://app.pr0ta.com) creative production plugin.

## What's inside

| Plugin | Description |
|--------|-------------|
| [`pr0ta`](https://github.com/jeffamerican/pr0ta-plugin) | 12-skill bundle that drives the full PR0TA API — image, video, audio, music, consistency, sync, editorial, timeline, downloading, prompting, api, and the orchestration hub. |

## Install

### 1. Open Claude Code (or Cowork mode) and add this marketplace

```
/plugin marketplace add jeffamerican/pr0ta-marketplace
```

### 2. Install the plugin

```
/plugin install pr0ta@pr0ta-tools
```

Or interactively: `/plugin` → **Discover** tab → **pr0ta** → Enter.

### 3. Prerequisites (Claude desktop app)

The plugin talks to a live API and runs local tools like `ffmpeg`, so the desktop app must be opened up:

1. **Settings → Capabilities → Network access → All domains (allowlist)**
2. Allow local tool installs so Claude can fetch `ffmpeg`, `ffprobe`, `jq`, and Python packages on first use.

See the [plugin README](https://github.com/jeffamerican/pr0ta-plugin#before-you-install--claude-desktop-prerequisites) for the full prerequisites and troubleshooting guide.

### 4. Provide your PR0TA Personal Access Token

Grab a PAT from [app.pr0ta.com](https://app.pr0ta.com) → **Settings → API Keys**, then either export it (`export PR0TA_PAT=pat_xxx`) or paste it at the start of a Cowork session.

## Updates

Auto-update is **off by default** for third-party marketplaces. To pull the latest version manually:

```
/plugin marketplace update pr0ta-tools
/plugin update pr0ta@pr0ta-tools
```

Or enable auto-update per marketplace under `/plugin` → **Marketplaces** tab.

## Links

- Plugin homepage: https://www.pr0ta.com/downloads/skills
- Plugin source: https://github.com/jeffamerican/pr0ta-plugin
- Platform: https://app.pr0ta.com

## License

MIT — see the plugin repo for details.
