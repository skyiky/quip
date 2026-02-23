# quip

An [OpenCode](https://opencode.ai) custom command that saves quick excerpts and takeaways from AI conversations to your Obsidian vault.

## What it does

During a conversation with OpenCode, run `/quip` to extract a specific answer, decision, code snippet, or insight and append it to a `Quips.md` file in your Obsidian vault. Each entry is timestamped and titled automatically.

## Install

Copy `commands/quip.md` to your OpenCode commands directory:

**Global** (available in all projects):

```
# Linux / macOS
cp commands/quip.md ~/.config/opencode/commands/

# Windows
copy commands\quip.md %USERPROFILE%\.config\opencode\commands\
```

**Per-project** (available only in that project):

```
cp commands/quip.md .opencode/commands/
```

## Configure

Open your installed copy of `quip.md` and replace `<VAULT_PATH>` with the path to your Obsidian vault's target directory. For example:

```
# Before
**Append** to `<VAULT_PATH>/Quips.md`

# After (example)
**Append** to `/home/you/ObsidianVault/AI Discussion/Quips.md`
```

## Usage

```
/quip the cors fix
/quip that database migration approach
/quip that last thing
```

The command extracts the relevant part of the conversation and appends it to your `Quips.md` file in this format:

```markdown
---

### CORS Fix for API Gateway
**Date:** 2026-02-22

Set `Access-Control-Allow-Origin` to the specific domain instead of `*`
when credentials are involved. The preflight `OPTIONS` handler also
needs to return the same header...
```

## Learn more

- [OpenCode custom commands](https://opencode.ai/docs/commands/)
- [OpenCode docs](https://opencode.ai/docs/)

## License

MIT
