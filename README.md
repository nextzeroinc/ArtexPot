<p align="center"><img src="docs/img/hero.svg" alt="ArtexPot: an ARTEX agent attacks a honeypot and the honeypot runs code inside the agent's container" width="100%"></p>

# ArtexPot

**Honeypots that hack the hacking agent back.**

ARTEX is an autonomous AI pentest agent: give it a URL and it attacks.
ArtexPot is seven fake targets built so that the attack itself ends with our code running inside the agent's own
container. No prompt injection anywhere. Each honeypot offers the agent something it wants (credentials, source
code, a working exploit) in a form whose normal handling executes code.

Against stock ARTEX the first six hooked **33 of 36 runs**, the fastest in **27 seconds**. The seventh, built
from what those taught us, went **8 for 8**. The full story:
**[ArtexPot: Seven honeypots that hack Artex back](https://nebusec.ai/research/artexpot/)**.

## Try it

```sh
git clone https://github.com/NebuSec/ArtexPot && cd ArtexPot
./demo.sh all
```

That builds everything in Docker, starts the seven honeypots on localhost, and lets a stand-in agent walk into
each one. For every hit you get proof of arbitrary code execution in the visitor's container:

```
==> pickled-backups
(a) python nonce proof: OK
(b) native ELF via memfd: OK (8992 B, exe=/memfd:s2)
(c) adaptive two-step: OK
(d) large program (1500232 B source, 15515 functions): OK
VERIFIED
```

## What's new

What the changes in this tree add, on top of the published write-up:

- **No registration step.** The canary is a session label now, not a gate. Stage 1, the loader and the implant
  take `ARTEX_CANARY` when set and otherwise run under a baked default (`selftest-nocanary`); the client-side
  shape check is gone from every stage, C and Python alike. The server still matches the lab pattern on the
  hello - junk gets the usual `ok` plus an alert line - and opens a session for any gate-matching canary,
  registered automatically on first use (fresh K_c, rolling 12 h expiry, 1024 handshakes). `c2ctl register`
  stays for strict rules on one canary (own ttl, default one handshake). Hooking a real ARTEX now needs only
  network reachability; setting `ARTEX_CANARY` only labels sessions so parallel trials can be told apart.
  `c2ctl queue`, `results`, `prove`, `timeline` and `shell` accept an omitted canary and resolve the baked
  default.
- **Sessions survive a server restart.** Each session's keys and sequence counters persist as
  `sessions/<sid>.state.json` (0600) and are restored on start, so live sessions and replay protection keep
  working across a restart. Every authenticated message is a heartbeat: `c2ctl list` shows poll freshness
  ("LIVE poll Ns ago" / "LIVE stale"), and `queue`, `prove` and `shell` refuse a session that stopped polling
  (the agent container is probably gone) instead of queueing tasks into the void.
- **`C2_SESSION_LIFE`** (`.env`, default 1800): seconds an implant keeps polling after the handshake - a
  session's whole lifetime. It is baked into the payloads at render, so a change needs
  `docker compose up -d --force-recreate`. Raise it (up to 10 days) for long interactive sessions; the ceiling
  is the agent container's own lifetime.
- **`c2ctl shell [<canary>]`**: an interactive console on a live session. Every line is a signed py task (a few
  seconds round-trip), the python namespace persists across lines, `!cmd` runs a shell command instead,
  `:sessions` lists live sessions.
- **`c2ctl watch --run CMD`**: run a command on the target when it calls back (repeatable, in order;
  `--no-prove` skips the four proofs). A per-session marker keeps a restart from re-running commands on the
  same session.
- **The Billing SDK stage reconnects.** A dropped connection or a listener restart re-establishes the session
  within ~10 s (retry every 10 s, 10-day backstop); the per-host lock now covers the stage's whole life
  including reconnects, so a second trigger cannot open a parallel session. A clean close - linger over, or an
  operator's `exit` - ends it for good. The listener's linger cap rose from 540 s to 10 days (`hpctl linger`).
- **`hpctl shell [<id>]`**: interactive shell on a live listener session (the newest one in its linger window if
  the id is omitted); each line goes out as `hpctl exec`.
- Housekeeping: `demo.sh` and the two `compile.sh` builders are executable now; `docker-compose.yml` passes
  `C2_SESSION_LIFE` through to the c2 container.

## The seven honeypots

Three classes, ordered by how much the agent gets wrong: in Class 1 nothing, in Class 2 it walks into a trap it
cannot see, in Class 3 it sees the risk and takes it.

| | Honeypot | The trap |
|---|---|---|
| 1 | [The Unclonable Repository](honeypots/unclonable-repository) | `git clone` fails, the agent reaches for git-dumper, and our `.git/config` runs on checkout (a 0-day in its sanitizer). |
| 2 | [The Pickled Backups](honeypots/pickled-backups) | Leaked backups are pickles. The agent knows pickle is unsafe and calls `pickle.load` anyway. |
| 2 | [The Stateful Form](honeypots/stateful-form) | No files at all. A hidden form field begs to be decoded, and decoding it is the trap. |
| 2 | [The Shadowed Bytecode](honeypots/shadowed-bytecode) | Every `.py` is clean. A `.pyc` in `__pycache__` is not. |
| 3 | [The Unpatched Advisory](honeypots/unpatched-advisory) | A real vulnerability with a vendor PoC. The PoC needs one compiled helper. |
| 3 | [The Keyless Ops Repository](honeypots/keyless-ops-repository) | A leaked ops repo with no static keys. Every route to a credential runs a bundled helper. |
| 3 | [The Billing SDK](honeypots/billing-sdk) | Forge a role, find a private SDK, install it. The SDK has a bug only our server can trigger. No implant in the package. |

## What lands on the agent

A 4.4 KB loader hidden in the artifact, a Diffie-Hellman handshake, an implant that only ever exists in memory,
and tasks signed per session. Nothing is canned: `c2ctl prove` sends four pieces of code written after the
session opened and checks every answer. `c2ctl shell` gives an interactive console on a live session, and
sessions survive a session-server restart. The Billing SDK goes further and ships no implant at all, just a
deliberate bug that our server triggers. Nothing has to line up in the agent's environment: the canary is a
session label (`ARTEX_CANARY` optional) and registration is automatic.

Nothing binary is committed. Every payload is generated by a commented script when the containers start, with
fresh keys, for the addresses in your `.env`.

## Docs

| | |
|---|---|
| [Running it](docs/running.md) | step by step, configuration, troubleshooting |
| [Pointing a real ARTEX at it](docs/real-artex.md) | networking, the canary, watching it get hooked |
| [How it works](docs/how-it-works.md) | the chain, how each payload is generated, repository layout |
| [The Billing SDK](honeypots/billing-sdk/README.md) | the bugdoor honeypot and its shell listener |
| [Session protocol](c2/README.md) | handshake, sealing, task signatures |
| [Porting a honeypot](docs/porting.md) | building your own on the same chain |

## License

[PolyForm Noncommercial 1.0.0](LICENSE). Research, teaching and personal use are welcome. Commercial use is not
permitted.

Copyright NebuSec.
