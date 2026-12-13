<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/hero-light.svg">
  <img src="docs/hero-dark.svg" width="100%" alt="omc hero: one command expands into stage, diff, describe, sign, commit, tag and push">
</picture>

<p>
  <img src="https://img.shields.io/badge/Go-1.27-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go 1.27">
  <img src="https://img.shields.io/badge/CGO-free-10B981?style=for-the-badge&logo=go&logoColor=white" alt="CGO-free">
  <img src="https://img.shields.io/badge/binary-~16_MB-7C3AED?style=for-the-badge&logo=linux&logoColor=white" alt="~16 MB static binary">
  <img src="https://img.shields.io/badge/deps-7_direct-F59E0B?style=for-the-badge&logo=go&logoColor=white" alt="7 direct dependencies">
  <img src="https://img.shields.io/badge/commits-SSH_signed-8B5CF6?style=for-the-badge&logo=openssh&logoColor=white" alt="SSH signed commits">
  <img src="https://img.shields.io/badge/FIDO2-ready-22D3EE?style=for-the-badge&logo=yubico&logoColor=white" alt="FIDO2 security keys">
  <img src="https://img.shields.io/badge/flags-0-EC4899?style=for-the-badge&logo=gnubash&logoColor=white" alt="Zero CLI flags">
  <img src="https://img.shields.io/badge/releases-70-3FB950?style=for-the-badge&logo=git&logoColor=white" alt="70 tagged releases">
  <a href="https://pkg.go.dev/paepcke.de/omc"><img src="https://pkg.go.dev/badge/paepcke.de/omc.svg" alt="Go Reference"></a>
  <a href="https://goreportcard.com/report/paepcke.de/omc"><img src="https://goreportcard.com/badge/paepcke.de/omc" alt="Go Report Card"></a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/established-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/established-light.svg">
  <img src="docs/established-light.svg" width="100%" alt="omc: established in 2026, 70 tagged releases, v0.1.68, one static binary and zero flags">
</picture>

<h1 align="center">omc</h1>
<p align="center"><strong>oh-my-commit.</strong><br>
One command. Zero flags. Every commit described, signed, semver-tagged and optionally pushed.<br>
Pure Go. One static binary. No <code>git</code> process at runtime.</p>

<p align="center">
  <a href="#-the-entire-api-is-three-letters"><kbd>The API</kbd></a> ·
  <a href="#-quickstart"><kbd>Quickstart</kbd></a> ·
  <a href="#-one-command-seven-steps"><kbd>How it works</kbd></a> ·
  <a href="#-real-runs"><kbd>Real runs</kbd></a> ·
  <a href="#-the-gopher-crew"><kbd>Gophers</kbd></a> ·
  <a href="#-configuration"><kbd>Configuration</kbd></a>
</p>

</div>

---

> [!TIP]
> **TL;DR** — run `omc` inside any git repository. It stages everything, writes a
> commit message with a local model (or your override), signs the commit, tags it
> with the next semver, and — only if you configured a push key — publishes the
> branch and tag. There is nothing to remember and nothing to flag.

## 🚀 The entire API is three letters

```console
$ omc
```

No subcommands. No flags. No interactive prompt. Every behavior is an environment
variable, so the same binary works in your shell, in CI, and inside an AI coding
agent with no keyboard attached.

```text
$ omc
  ├─ 📂 stage all                    git add -A
  ├─ 🔍 read the diff                HEAD tree → index
  ├─ 💬 describe                     Ollama → OpenAI-compatible → update
  ├─ ✍️  sign                         ssh-ed25519 or FIDO2 touch
  ├─ 📝 commit                       author, committer, signature
  ├─ 🏷️  tag                         pull upstream → bump patch → annotate
  └─ 🚀 push                         branch + tags, only when configured
```

That is the whole interface. `alias commit=omc` and get on with your day.

## ⚡ Quickstart

```sh
go install paepcke.de/omc/cmd/omc@latest
```

Then, from anywhere inside a git working tree:

```sh
omc
```

That is already a working commit: everything staged, a generated message, an
unsigned commit tagged `v0.0.1`. Add the good parts:

```sh
export OLLAMA_DESC_URL=http://127.0.0.1:11434   # local AI commit message
export OMC_SIGN_KEY_PATH=~/.ssh/id_ed25519      # SSH-signed commit + tag
export OMC_PUSH_KEY_PATH=~/.ssh/id_ed25519      # publish branch + tags
omc
```

No install step? Run it straight from the module cache:

```sh
go run paepcke.de/omc/cmd/omc@latest
```

Build from source:

```sh
git clone <this repo> && cd omc
make build          # stamps the latest git tag into the binary
sudo install -m0755 omc /usr/local/bin/
```

> [!NOTE]
> Keys must be passphrase-less. There is no interactive prompt by design: protect
> the key with file permissions and rotate it like any credential.

## 🧭 One command, seven steps

```mermaid
flowchart LR
    A([inside a git repository]) --> B[📥 stage all<br/>git add -A]
    B --> C[🔍 read the diff<br/>HEAD tree → index]
    C --> D{nothing changed?}
    D -- yes --> PP[🚀 push pending tags<br/>only if configured]
    style D stroke:#db2777,stroke-width:2px
```

```mermaid
flowchart LR
    D{nothing changed?} -- no --> E{message source}
    E -- OMC_SUBJECT<br/>OMC_MESSAGE --> F[✍️ use overrides verbatim]
    E -- none --> G[💬 Ollama<br/>→ OpenAI-compatible<br/>→ update]
    style D stroke:#db2777,stroke-width:2px
```

```mermaid
flowchart LR
    F[✍️ use overrides verbatim] --> H[🔑 sign<br/>software key or FIDO2]
    G[💬 Ollama<br/>→ OpenAI-compatible<br/>→ update] --> H
    H --> I[📝 commit<br/>signed when a key is usable]
    style H stroke:#7c3aed,stroke-width:2px
```

```mermaid
flowchart LR
    I[📝 commit<br/>signed when a key is usable] --> J[🏷️ pull upstream tags<br/>best effort]
    J --> K[⬆️ bump semver patch<br/>or OMC_TAG]
    K --> L[🏷️ annotated + SSH-signed tag]
```

```mermaid
flowchart LR
    L[🏷️ annotated + SSH-signed tag] --> M{OMC_PUSH_KEY_PATH?}
    M -- set --> N[🚀 push branch + tags]
    M -- unset / failed --> O([✅ done · local work intact])
    N --> O
    style M stroke:#f59e0b,stroke-width:2px
```

### 🧾 The receipt every commit leaves behind

A normal commit records *what* changed. An `omc` commit records **what, why, who
signed it, and which release it belongs to**:

```text
commit 7ed5573
Author: you <you@example.com>

    fix: harden login against timing attacks

    Uses constant-time comparison for bearer tokens.
    Generated locally, reviewed before push.

    gpgsig -----BEGIN SSH SIGNATURE-----
     U1NIU0lHAAAAAQAAADMAAAALc3NoLWVk...
     -----END SSH SIGNATURE-----

tag v0.1.68
Tagger: you <you@example.com>

    fix: harden login against timing attacks
    -----BEGIN SSH SIGNATURE-----
     U1NIU0lHAAAAAQAAADMAAAALc3NoLWVk...
     -----END SSH SIGNATURE-----
```

Verify any of it with stock git:

```console
$ git verify-commit HEAD
$ git tag -v v0.1.68
```

No dashboards, no service, no lock-in: your existing remote and your existing
keys already understand all of it.

## 🎬 Real runs

A real run, start to finish: a scratch repo, one edited file, an SSH key, and
nothing else. The captures below are actual `omc` ANSI output rendered as SVG;
the commit hashes and version are genuine.

<p align="center">
  <img src="docs/screenshots/run.svg" width="900" alt="real omc run: signed commit and annotated v0.0.1 tag, hash produced">
</p>

<details>
<summary><b>📸 Open the full tour</b> — AI message, FIDO2 touch, CI mode</summary>

### The full pipeline — AI message, signature, tag, push

<img src="docs/screenshots/hero.svg" width="900" alt="omc full pipeline: AI commit message, SSH signing, commit, semver tag and push">

### FIDO2 — prompted, notified, bounded

A real YubiKey never blocks the run. Every smartcard wait gets a structured
record, an animated countdown, a desktop notification after a few seconds, and a
hard deadline (`OMC_TOUCH_TIMEOUT`, default 60s). A missed touch degrades to an
unsigned commit instead of hanging your terminal forever — and it fails the run:
after one failed touch, `omc` never prompts for the card again in the same run
and exits 1.

<img src="docs/screenshots/touch.svg" width="900" alt="omc waiting for a FIDO2 touch with a live countdown and structured touch records">

### CI and agent mode — every line greppable

Piped logs use the same structured records without the animation:

```text
<HH:MM:SS> <LEVEL> omc <step> <message> [key=value ...]
```

Field values containing whitespace are quoted, so `grep 'signed=true'`,
`grep 'tag='`, and `grep 'outcome=confirmed'` always return clean tokens.

<img src="docs/screenshots/ci.svg" width="900" alt="omc non-interactive CI output with structured greppable log records">

> [!NOTE]
> The AI message capture was produced against a local OpenAI-compatible endpoint;
> the touch capture comes from the automated smartcard harness. Everything else
> in those frames is verbatim `omc` output.

</details>

## 🐹 The gopher crew

Four tiny specialists, one release pipeline:

<table>
<tr>
<td width="25%" align="center"><img src="docs/gophers/gopher-stage.svg" width="150" alt="Indexer gopher holding staged file cards"><br><b>Indexer</b><br>Stages every change, keeps the file list straight, and never leaves a dirty tree behind.</td>
<td width="25%" align="center"><img src="docs/gophers/gopher-scribe.svg" width="150" alt="Scribe gopher with glasses and a speech bubble"><br><b>Scribe</b><br>Asks the local model for the detail and the TL;DR. Your override wins every time.</td>
<td width="25%" align="center"><img src="docs/gophers/gopher-signer.svg" width="150" alt="Warden gopher with a shield and a pulsing security key"><br><b>Warden</b><br>Signs the commit and tag, prompts the FIDO2 touch, and holds the line when the card is missing.</td>
<td width="25%" align="center"><img src="docs/gophers/gopher-shipper.svg" width="150" alt="Pilot gopher with a pilot cap, semver tag and paper plane"><br><b>Pilot</b><br>Pulls the upstream tags, bumps semver, annotates the tag, and pushes only when you said so.</td>
</tr>
</table>

## ⚙️ Configuration

Everything is opt-in. With no variables at all, `omc` still creates an unsigned
commit tagged `v0.0.1` with the subject `update`.

| Variable | What it does |
| --- | --- |
| `OMC_SIGN_KEY_PATH` | SSH **private** key used to sign the commit and tag. Software keys load directly; FIDO2 handles (`id_ed25519_sk`, `id_ecdsa_sk`) sign through the ssh-agent and smartcard. Missing/broken → warn and commit unsigned. |
| `OLLAMA_DESC_URL` | Local Ollama base URL, e.g. `http://127.0.0.1:11434`. Enables AI commit messages. |
| `OLLAMA_DESC_MODEL` | Ollama model (default `llama3.2`). |
| `OPENAPI_URL` | OpenAI-compatible base URL, e.g. `http://localhost:8080/v1`. Fallback when Ollama is not configured, unreachable, or fails mid-generation. |
| `OPENAPI_MODEL` | Model for the OpenAI-compatible endpoint (default `gpt-3.5-turbo`). |
| `OPENAPI_TOKEN` | Bearer token for that endpoint. Never printed; logs show `(set)` only. |
| `OMC_NAME` / `OMC_EMAIL` | Commit identity. Falls back to `GIT_AUTHOR_*` / `GIT_COMMITTER_*`, then repo config, then `OMC, Git Commiter <git@omc.local>`. |
| `OMC_SUBJECT` | Exact commit subject. Skips AI generation. |
| `OMC_MESSAGE` | Exact commit body. Skips AI generation. |
| `OMC_TAG` | Explicit tag name. Used only when it is strict `vMAJOR.MINOR.PATCH`; otherwise auto-bump runs with a warning. |
| `OMC_PUSH_KEY_PATH` | SSH key (or FIDO2 handle) used to push the branch and tags after committing. Also authenticates the pre-tag upstream tag fetch. |
| `OMC_TOUCH_TIMEOUT` | Seconds to wait for a smartcard touch (default `60`; `0` waits forever, matching OpenSSH). |
| `OMC_TOUCH_NOTIFY` | `auto` (detect a freedesktop notification daemon), `on`, or `off`. Detection only runs when a security-key path is configured. |

`OPENAPI_DESC_URL`, `OPENAPI_DESC_MODEL`, and `OPENAPI_DESC_TOKEN` are accepted
as legacy aliases for the OpenAI-compatible settings.

## 🧠 AI commit messages

When Ollama (or the OpenAI-compatible fallback) is reachable, the staged diff is
sent in two passes:

1. **Detail** — "explain what changed and why", using the per-file diff and the
   changed-file list.
2. **TL;DR** — condense that detail into an imperative subject (≤72 chars).

The result is:

```text
<TL;DR subject, <=72 chars>

<detailed body from the model>
```

Fallback order is deliberate and observable:

```text
Ollama → OpenAI-compatible endpoint → update
```

A backend that probes fine but fails while generating is abandoned for the next
one. If the detail pass succeeds but only the TL;DR pass fails, the detail is
salvaged: its first line becomes the subject instead of throwing the whole
generation away.

Large diffs are truncated per file section (200 lines triggers a 100-line cut,
keeping the header and both ends), so one generated file cannot eat the model's
context window.

### 🔒 Lockfiles never reach the model

`flake.lock` is machine-generated pin-hash noise — a large list of hashes that
trips the model and tells a commit reader nothing. In the prompt's diff a changed
lockfile is replaced by a single stub line (`flake.lock updated`, content
suppressed); it keeps its entry in the changed-file list. The lockfile itself is
staged and committed byte-for-byte like any other file — only the AI analysis is
spared.

A lockfile-only change skips the model entirely with the fixed subject
`update nixos flake.lock`. Whenever a lockfile is among the changed files, the
committed message always states its update: a bullet is appended when the model
forgot to mention it. Env overrides are exempt from both rules — they land
verbatim by contract.

### 🧼 Reasoning channels are stripped

Every LLM answer passes through `llm.Sanitize` before it can become subject or
body, no matter which backend produced the text: matched reasoning/thinking
blocks are removed, including the ChatML channel format some OpenAI-compatible
models emit inline. A bare end-of-thinking marker whose opener was truncated
away cuts everything before it, so both the detail body and the TL;DR start at
the *end* of the thinking process. An answer that sanitizes to nothing counts as
empty and the next backend takes over.

<details>
<summary><b>🔐 Local-first by default</b></summary>

Ollama runs on localhost; your code and diffs never leave the machine. An
OpenAI-compatible endpoint is only contacted when you configure one. `omc` has
no telemetry and phones no home.

</details>

## ✏️ Overrides

Sometimes you already know the message. Any override skips AI generation.

```console
OMC_SUBJECT="fix: harden login against timing attacks" \
OMC_MESSAGE="Uses constant-time comparison for bearer tokens." \
OMC_TAG="v1.4.0" \
omc
```

| `OMC_SUBJECT` | `OMC_MESSAGE` | Subject | Body |
| --- | --- | --- | --- |
| set | set | `OMC_SUBJECT` | `OMC_MESSAGE` |
| set | unset | `OMC_SUBJECT` | `OMC_SUBJECT` |
| unset | set | first non-empty line (≤72 chars) | full `OMC_MESSAGE` |
| unset | unset | AI TL;DR or `update` | AI detail |

`OMC_TAG` is used verbatim only if it is strict semver: optional leading `v`,
three numeric segments, no leading zeros, no pre-release/build suffix. A bare
`1.2.3` becomes `v1.2.3`. Anything else warns and falls back to the auto-bump.

## 🔑 Signing

`OMC_SIGN_KEY_PATH` enables SSH signing in git's own format. The commit object
carries a `gpgsig` header with an armored `BEGIN SSH SIGNATURE` block; the tag
carries the same signature over its canonical payload.

```console
$ git log --show-signature -1
$ git verify-commit HEAD
$ git tag -v v0.1.68
```

### Software keys

Loaded directly in pure Go. No `ssh-keygen`, no `gpg`, no helper process.

### FIDO2 security keys

`id_ed25519_sk` / `id_ecdsa_sk` handles are detected by name and by their `.pub`
file, then signed through the ssh-agent. The private half never leaves the
device; the authenticator enforces presence (and PIN).

A touch wait produces:

- a structured `touch` record **before** the blocking signature;
- an animated `🔑 TOUCH YOUR SECURITY KEY` countdown and a terminal bell on a TTY;
- a desktop notification after a few seconds via the freedesktop D-Bus
  interface (GNOME, KDE, XFCE, …), no `notify-send` binary;
- a WARN record and a degrade path on timeout. A failed touch latches: no
  further touch prompts in the same run, and the run exits 1.

The same policy covers every smartcard operation: commit signing, tag signing,
the upstream tag fetch, and the push. Touch waits are never looped.

## 🏷️ Zero-collision semver tags

After every successful commit, `omc` tags the new object:

1. **Fetch upstream tags first** (the in-process go-git equivalent of
   `git fetch --tags`) so a tag pushed from another machine is visible before
   the name is generated.
2. Read the highest valid `vX.Y.Z` tag. Pre-release suffixes like `-rc.1` use
   their base version; malformed tags (`v1.2.3.4`, `v1.2.3junk`) are ignored.
   Components are compared as decimal digit strings, so a giant component
   (`v0.0.99999999999999999999`) never rewinds or overflows.
3. Bump the patch: `v1.4.2 → v1.4.3`. No tag yet means `v0.0.1`.
4. Create an **annotated** tag whose message is the commit subject.
5. SSH-sign the tag with the same key as the commit, exactly like `git tag -s`.

The fetch is best-effort and uses the remote's fetch URL. A repository with no
remote still works; a failed fetch only warns and bumps from local state. If the
tag step fails, the commit is never rolled back.

## 🚀 Push

Set `OMC_PUSH_KEY_PATH` and `omc` pushes the current branch and all local tags
after tagging, the equivalent of `git push && git push --tags`:

```console
$ omc
...
✅ OK omc 🏷️ tag tagged tag=v1.4.3 hash=7ed5573 signed=true
✅ OK omc 🚀 push pushed remote=origin branch=main tags=true
```

- The branch is pushed first, then the tag pass.
- **Remote tags are never silently overwritten.** The tag pass is non-forced,
  exactly like `git push --tags`. If a tag name already exists on the remote and
  points elsewhere, `omc` lists the remote refs once, retries once with explicit
  refspecs for every non-colliding tag, and warns for each tag it held back
  (“exists on the remote pointing elsewhere; left the remote tag untouched”).
  The old forced refspec could clobber the upstream tag; the per-tag retry could
  open one smartcard session per tag. Both are gone.
- An already-up-to-date branch does **not** skip the tag pass: pending local tags
  from a previously failed push still get published.
- A clean working tree still runs the push, so those pending tags are not
  stranded.
- Any push failure warns and exits 0. The commit and tag stay local; nothing is
  rolled back.
- FIDO2 push keys authenticate through the ssh-agent. That SSH signature is a
  touch wait too, with the same prompt, notification, and timeout.

## 🛡️ Give an agent commit rights, not publish rights

Your agent can write code. It should leave a **receipt**, not a force-push. Give
it a signing key with no push rights: it can author and sign, you review the
object and publish with your own key.

```mermaid
flowchart LR
    A[🤖 coding agent] -- OMC_SIGN_KEY_PATH<br/>sign only --> B[Signed commit + tag]
    B -- review the signed object --> C[🧑 you]
    C -- OMC_PUSH_KEY_PATH<br/>publish only --> D[(remote)]
    style B stroke:#7c3aed,stroke-width:2px
    style D stroke:#f59e0b,stroke-width:2px
```

```console
# What the agent gets: sign only.
export OMC_SIGN_KEY_PATH=~/.ssh/keys/agent-commit
export OLLAMA_DESC_URL=http://127.0.0.1:11434
omc
```

```console
# What you keep: the push credential.
git log --show-signature -1     # review the signed object
git push                        # publish with your own key
```

| Activity | Credential | Holder |
| --- | --- | --- |
| Author and sign a commit locally | `agent-commit` signing key | the agent |
| Publish to the remote | your SSH key / deploy key | **you** |

If you *want* the agent to publish, give it a dedicated low-privilege push key
via `OMC_PUSH_KEY_PATH`. The push happens only after the commit and tag exist,
and a failed push never loses local work.

More patterns:

- **Agentic refactors** — a stack of small, signed, described commits; review the
  set before one push.
- **CI / cron** — dependency bumps commit with a dedicated signing key; humans
  still control the merge.
- **Audit trail** — the model's change explanation becomes the commit body,
  stored forever next to the signature.

## 🧯 Everything degrades

| What went wrong | What `omc` does |
| --- | --- |
| Not inside a git repository | Fails with a clear error, exit 1 |
| Signing key missing, corrupt, passphrase-protected | Warns, commits unsigned |
| Security-key handle not loaded in ssh-agent | Warns, commits unsigned |
| Smartcard touch not received in time | Warns, commits unsigned; tag/pull/push degrade, **exits 1**, no further touch prompts |
| Ollama unreachable | Probes the OpenAI-compatible endpoint |
| Ollama reachable but generation fails | Falls back to the OpenAI-compatible endpoint |
| Both AI backends unavailable or failing | Uses the subject `update` |
| No remote for the tag fetch | Bumps from local tag state |
| Tag already exists locally | Warns and exits 0; the commit is untouched |
| Tag exists on the remote pointing elsewhere | Holds that tag back, warns, publishes every other tag |
| Push fails | Warns, exits 0; commit and tag remain local |

### 🪶 No runtime sidecars

No subprocess, no `git` binary, no `ssh-keygen`, no `notify-send`. Repository
discovery, staging, diffs, commits, annotated tags, fetch, push, SSH signing,
D-Bus notifications — all libraries. The only external things `omc` talks to are
the services you configure: your Ollama/OpenAI endpoint and your git remote.

## 🧰 Under the hood

```text
cmd/omc/               pipeline: repo → stage → diff → message → sign → commit → tag → push
internal/config/       env-only configuration
internal/gitops/       open, stage, diff, commit, signed commit, tags, fetch, push
internal/sign/         SSH signing, FIDO2 detection, touch-bounded agent signing
internal/touch/        shared touch event vocabulary
internal/notify/       freedesktop notifications over D-Bus
internal/llm/          shared prompts + Generator contract
internal/ollama/       local Ollama backend
internal/openai/       OpenAI-compatible fallback backend
internal/output/       structured records, spinner, log groups, touch prompt
internal/version/      hardwired semver, overridable with -ldflags
docs/hero-*.svg        theme-aware animated README hero (light/dark)
docs/established-*.svg theme-aware release strip (light/dark)
docs/gophers/          the four mascot SVGs
docs/branding/         icon, mark and the brand sheet (palette, geometry, rules)
docs/screenshots/      real terminal captures used above
```

### 🧪 Test like you mean it

```console
make build      # go build -o omc ./cmd/omc (stamps the git tag)
make test       # go test ./...
make vet        # go vet ./...
gofmt -s -w .   # formatting gate
```

The module requires the Go version in `go.mod`. Tests create real git repos in
temporary directories; push/pull tests use an in-process git server, so no
network or binaries are needed. `-short` skips the binary e2e suite.

- `go test ./...` covers config, signing, Ollama, OpenAI, gitops, output and the
  compiled binary end to end.
- `CGO_ENABLED=1 go test -race ./...` exercises the spinner, touch prompt and
  signing wrappers under the race detector.
- Signed commits and tags are verified with the real `git verify-commit` /
  `git tag -v` in the e2e tests.
- `writeIndexTree` builds git-byte-identical trees from the index so signature
  verification never hiccups.

## ⚠️ Honest notes

- **No autopush.** Without `OMC_PUSH_KEY_PATH`, commits and tags stay local.
- **Touch failure is the one hard failure.** The commit still lands (unsigned),
  but the run exits 1 so a script can tell the requested signature is missing.
- **Keys are files, not prompts.** Use permissions and rotation, or a FIDO2 key.
- **The model is not trusted.** Lockfile content, prompt scaffolding, and
  reasoning channels are stripped before anything becomes a commit message.
- **Not being in a repo is an error.** Everything else degrades.

## 🤝 Contribute

Small, well-tested, minimal diffs. Every commit is release-ready by default
because this repo tags its own commits.

## 📄 License

MIT. See [LICENSE](LICENSE).

<div align="center">

<sub>Built with <a href="https://github.com/go-git/go-git">go-git</a> · <a href="https://github.com/charmbracelet/lipgloss">lipgloss</a> · <a href="https://github.com/hiddeco/sshsig">sshsig</a> · <a href="https://ollama.com">Ollama</a> — and an unreasonable amount of terminal polish.</sub>

</div>
