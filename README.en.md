[English](README.en.md) · [简体中文](README.md)

# dsh-plugin-sudo

A `sudo_run` tool plugin for [DeepSeek Harness](https://github.com/deepseek-ai).

When an agent needs root, it asks for the sudo password **in the DSH question
panel** — masked input, and the password goes straight from the panel into
`sudo`'s stdin. It never shows up in tool arguments, tool results, session logs,
or the model context.

```
question panel (masked) ──▶ plugin process memory ──▶ sudo stdin ──▶ child stdin
```

The model only ever sees `command` and the returned stdout / stderr.

## Install

The plugin only depends on `node:child_process`. No npm dependencies, no build
step.

### Option 1: clone into the profile's plugin directory (simplest)

```bash
git clone https://github.com/lovesion/dsh-plugin-sudo.git \
  "${DSH_HOME:-$HOME/.dsh}/profiles/dsh-tui/plugins/dsh-plugin-sudo"
```

Then append this to the profile's `cordis.patch.yml`:

```yaml
- insert:
    - id: tool-sudo
      name: "./plugins/dsh-plugin-sudo/index.mjs"
```

Restart DSH (or wait for Cordis to hot-reload) and `sudo_run` shows up in the
tool list.

### Option 2: install as an npm bundle

If the package were published to npm:

```bash
dsh plugin --profile dsh-tui add dsh-plugin-sudo
```

The `cordis.patch.yml` inside the package (`dsh.bundle.patch` points at it)
would insert the plugin into the profile. The package is **not published to
npm** right now, so this path is unavailable.

### Compatibility

Tested on DSH 0.19.0 / Node.js 26 / Arch Linux. The plugin only uses two host
services: `tools` and `userQuestions`.

## Usage

Tool name: `sudo_run`.

| Argument | Required | Description |
|---|---|---|
| `description` | yes | Short active-voice description, shown in the password prompt |
| `command` | yes | Command run with `bash -lc` |
| `timeoutMs` | no | Timeout in ms, default `120000`, max `600000` |

Returns `{ exitCode, stdout, stderr }`. A non-zero exit code is a normal result
for the agent to interpret; timeout returns `124`, cancellation returns `130`.
stdout and stderr are each truncated to the last 32 KB.

## How it works

1. Run `sudo -n true` first. If the sudo timestamp is still valid, the cached
   credentials are used and you are not prompted.
2. Otherwise ask through `userQuestions` with `secret: true`, headed
   "sudo password".
3. Write the password to `sudo -S -p ''`'s stdin (not argv, so `ps` cannot see
   it), then zero the buffer with `Buffer.fill(0)`.
4. No input or cancellation returns `130` explicitly instead of failing
   silently.

## Security boundary

- The password travels in the JSON-RPC reply, from the question panel straight
  into plugin memory — **never through chat messages**.
- The plugin does not log or persist the password. The password string is an
  immutable JS string and cannot be wiped in place; that is a language limit.
  The `Buffer` side is zeroed.
- The plugin does not cache the password; it reuses sudo's own timestamp.
- The privilege itself is the point: **make sure you trust this plugin before
  installing it**. All of its behavior fits in 177 lines of `index.mjs`.

## Known limitations

- If sudo is configured with `requiretty`, the stdin pipe fails.
- **Do not pass `yay` / `paru` directly**: they call sudo again internally and
  cannot see stdin, so they fail with "a terminal is required to read the
  password". Use the equivalent `pacman` command, or run `sudo -v` in a
  terminal first.
- If the question panel is not masked (`•`), the host UI ignores the `secret`
  field. The password still never enters the model context; it is only visible
  while typing.
- Native Windows is not supported (it relies on Unix `sudo`).

## License

MIT
