# quip

Save conversation excerpts to Obsidian with a single OpenCode command.

## How it works

Type `/quip` during an OpenCode session to grab part of the conversation and append it to a `Quips.md` file in your Obsidian vault. The command extracts the relevant section, adds a title and date, and writes it to the file.

```
/quip the cors fix
/quip that database migration approach
/quip that last thing
```

Each entry looks like this:

```markdown
---

### CORS Fix for API Gateway
**Date:** 2026-02-22

Set `Access-Control-Allow-Origin` to the specific domain instead of `*`
when credentials are involved. The preflight `OPTIONS` handler also
needs to return the same header...
```

## Install

Copy `commands/quip.md` to your OpenCode commands directory.

**Global** (available in all projects):

```sh
# Linux / macOS
cp commands/quip.md ~/.config/opencode/commands/

# Windows
copy commands\quip.md %USERPROFILE%\.config\opencode\commands\
```

**Per-project:**

```sh
cp commands/quip.md .opencode/commands/
```

## Configure

Open your copy of `quip.md` and replace `<VAULT_PATH>` with the actual path to your Obsidian vault directory:

```
# Before
**Append** to `<VAULT_PATH>/Quips.md`

# After
**Append** to `/home/you/ObsidianVault/AI Discussion/Quips.md`
```

## Links

- [OpenCode custom commands](https://opencode.ai/docs/commands/)
- [OpenCode docs](https://opencode.ai/docs/)

## License

MIT
