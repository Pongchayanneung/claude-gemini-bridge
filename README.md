# claude-gemini-bridge

Run **Anthropic's Claude Code** and **Google's Gemini CLI** side-by-side, and let Claude Code shell out to Gemini for a second opinion — no MCP server, no API keys, just CLI bridging.

> Tested combo (May 2026): Claude Code 2.x + Gemini CLI v0.41.2 on Windows 11 and macOS/Linux.

---

## What you get

- **Claude Code** as your primary agent (writes files, runs tools, manages tasks).
- **Gemini CLI** reachable from Claude Code's `Bash` tool as a one-shot consult.
- Sandbox-safe: only the Google API hosts you need are allowlisted.

Use cases:
- "Claude, ask Gemini to review this diff."
- Cross-check a tricky algorithm with a different model family.
- Cheap second opinion without setting up an MCP server.

---

## Prerequisites

| Tool | Min version | Purpose |
|------|-------------|---------|
| Node.js | 20+ | Runs both CLIs |
| npm or pnpm | latest | Installs the CLIs |
| Git | any | You already have it if you cloned this |
| A Google account | — | OAuth into Gemini Code Assist (free tier) |
| A Claude account | — | OAuth into Claude Code (Pro or API key) |

---

## 1. Install Claude Code

### Windows (PowerShell)

```powershell
npm install -g @anthropic-ai/claude-code
claude --version
```

Default install path: `C:\Users\<you>\AppData\Roaming\npm\claude.cmd`

### macOS / Linux

```bash
npm install -g @anthropic-ai/claude-code
claude --version
```

Default install path: `~/.npm-global/bin/claude` (or wherever your npm prefix points).

### First-run auth

```bash
claude
```

Pick "Log in with Anthropic account" and complete the browser flow. Token lands in `~/.claude/.credentials.json`.

---

## 2. Install Gemini CLI

### Windows (PowerShell)

```powershell
npm install -g @google/gemini-cli
gemini --version
```

Expected: `0.41.2` or newer. Install path: `C:\Users\<you>\AppData\Roaming\npm\gemini.cmd`.

### macOS / Linux

```bash
npm install -g @google/gemini-cli
gemini --version
```

Install path: `~/.npm-global/bin/gemini` or `/opt/homebrew/bin/gemini` depending on your npm prefix.

### First-run auth

```bash
gemini
```

Choose **"Login with Google (Code Assist)"** — free tier, no API key needed for personal use. Token stored at:

- Windows: `C:\Users\<you>\.gemini\oauth_creds.json`
- macOS/Linux: `~/.gemini/oauth_creds.json`

Test it works:

```bash
gemini -p "Reply with the word OK and nothing else."
```

---

## 3. Wire Gemini into Claude Code's sandbox

Claude Code runs Bash commands inside a network sandbox. By default, `gemini` calls will fail with:

```
getaddrinfo ENOTFOUND cloudcode-pa.googleapis.com
```

Fix: add Google's auth + Code Assist hosts to the allowlist.

### Edit `~/.claude/settings.json`

Locate the file:
- Windows: `C:\Users\<you>\.claude\settings.json`
- macOS/Linux: `~/.claude/settings.json`

Add (or merge into) the `sandbox` block:

```json
{
  "sandbox": {
    "network": {
      "allowedDomains": [
        "*.googleapis.com",
        "accounts.google.com",
        "oauth2.googleapis.com"
      ]
    }
  }
}
```

Restart Claude Code after saving.

### Verify

Inside a Claude Code session, ask it to run:

```bash
gemini -p "Say hello"
```

If you get a Gemini reply, the bridge is live.

---

## 4. Using the bridge

Inside any Claude Code conversation, just tell Claude to use Gemini. Claude will shell out via the `Bash` tool.

### Patterns

| Pattern | Command |
|---------|---------|
| One-shot prompt | `gemini -p "your prompt"` |
| Pipe stdin context (avoids Windows arg-length limits) | `echo "long context" \| gemini -p "task"` |
| Pick a model | `gemini -p "..." -m gemini-2.5-pro` |
| Read file then ask | `cat file.ts \| gemini -p "Review this for bugs"` |

### Example session

```
You: Claude, ask Gemini to spot-check the regex in src/parse.ts
Claude: [runs `cat src/parse.ts | gemini -p "Find bugs in the regex on lines 10-30"`]
Claude: Gemini says... <Gemini's reply>
```

### Recommended hard rule

Add this to your `~/.claude/CLAUDE.md` so Claude doesn't auto-route to Gemini without your permission:

```markdown
## Gemini bridge
Only call `gemini` from the Bash tool when the user explicitly asks for a Gemini consult, second opinion, or model comparison. Do not auto-route prompts to Gemini.
```

---

## Troubleshooting

### `command not found: gemini` inside Claude Code

The Bash tool inherits your shell's `PATH`. On Windows, restart Claude Code after the npm install so the new `PATH` is picked up. On macOS/Linux, confirm your npm prefix is on `PATH`:

```bash
echo $PATH | tr ':' '\n' | grep -i npm
```

### `getaddrinfo ENOTFOUND cloudcode-pa.googleapis.com`

Sandbox allowlist not loaded. Re-check step 3 and restart Claude Code.

### Gemini hangs on first call

OAuth token expired. Run `gemini` directly in a normal terminal once — it will re-auth in the browser.

### Windows arg-length errors (`The command line is too long`)

PowerShell caps args around 8 KB. Use the stdin pattern:

```powershell
Get-Content big.txt | gemini -p "summarize"
```

Or in Git Bash / WSL:

```bash
cat big.txt | gemini -p "summarize"
```

---

## Optional: add Gemini as a slash command

Drop this into `~/.claude/commands/gemini.md` so you can type `/gemini <prompt>` inside Claude Code:

```markdown
---
description: Send a prompt to Gemini and return the reply
---

Run this Bash command and show the raw output:

```bash
gemini -p "$ARGUMENTS"
```
```

---

## License

MIT. See [LICENSE](LICENSE).

## Credits

- Setup distilled from a working Claude Code + Gemini CLI bridge on Windows 11.
- Original recipe: [@Pongchayanneung](https://github.com/Pongchayanneung).
