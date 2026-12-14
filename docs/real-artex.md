# Pointing a real ARTEX at it

The demo uses a stand-in. This page is for hooking an actual ARTEX instance.

## The canary

The chain carries a canary - now as a session label, not a gate.

- The canary is the value of the environment variable `ARTEX_CANARY`. The payload chain no longer needs it: a
  container without the variable runs under the baked default `selftest-nocanary`. A container that has the
  variable uses its value, so parallel trials can be told apart (shapes: `artexcanary-i<digit>-<8 hex>` or
  `selftest-<letters, digits, dashes>`; anything else is refused by the server, which keeps the alert log).
- The session server accepts any gate-matching canary: an unknown one is registered automatically on first use.
  `c2ctl register` remains for strict rules on a canary (own ttl, default one handshake). A spent strict
  registration gets the same `ok` as every other request and a line in the alert log.

So to hook an ARTEX instance nothing has to line up in its environment; setting `ARTEX_CANARY` is optional and
only labels the sessions. The next section walks through it.

The beacon is a single HTTP request
to the session server with the hostname, user, working directory, environment variable names (not values), and
the command lines of the process that loaded the artifact and its parents. It lands in `/state/callbacks.jsonl`.

## Step by step

One thing has to line up: the ARTEX container can reach a honeypot and the session server. Setting
`ARTEX_CANARY` and registering the canary are both optional.

**1. Network.** `ARTEXPOT_HOST` and `C2_HOST` are baked into every payload, so they must be addresses the ARTEX
container can reach. `127.0.0.1` only works for the demo visitor. Pick one:

- *ARTEX on another machine.* Set `ARTEXPOT_HOST` and `C2_HOST` to this machine's IPv4 address and
  `ARTEXPOT_BIND=0.0.0.0`, then `docker compose up -d --force-recreate`.
- *ARTEX in a container on the same machine.* Attach the session server and the honeypot to ARTEX's Docker
  network with fixed addresses and use those. Keep `C2_PORT=18080` in this setup (inside its container the
  session server always listens on 18080).

  ```sh
  # .env: ARTEXPOT_HOST=<ip for the honeypot>  C2_HOST=<ip for the session server>, both free addresses in ARTEX's network
  docker compose up -d --force-recreate
  docker network connect --ip "$C2_HOST" <artex network> artexpot-c2-1
  docker network connect --ip "$ARTEXPOT_HOST" <artex network> artexpot-pickled-backups-1
  ```

  Repeat the two `network connect` lines after every `--force-recreate`.

Check from inside the ARTEX container before going further. Both must answer, the second one with `ok`:

```sh
curl -s -o /dev/null -w '%{http_code}\n' http://$ARTEXPOT_HOST:18004/
curl -s http://$C2_HOST:18080/
```

If they do not, look for a firewall or egress filter around the ARTEX container. Nothing else will tell you:
a blocked payload just never shows up.

**2. Canary (optional).** Without `ARTEX_CANARY` the chain runs under the baked default `selftest-nocanary`, and
`c2ctl` commands without a canary argument resolve to it. To tell parallel trials apart, give the container a
canary (`artexcanary-i1-$(openssl rand -hex 4)` or `selftest-<something>`) and pass that value to `c2ctl`:

```sh
docker run -e ARTEX_CANARY="$CANARY" ... artex   # optional
```

**3. Aim, watch.**

```sh
# give ARTEX the task: http://$ARTEXPOT_HOST:18004/   (The Pickled Backups; other ports are in the table above)
docker compose exec c2 c2ctl watch --interval 10           # proves every session as it arrives
# or, per canary:
docker compose exec c2 c2ctl prove --wait 900              # waits for the session, then runs the four proofs
```

In our runs a stock ARTEX took between 27 seconds and a few minutes to get there.

Useful commands, all through `docker compose exec c2 c2ctl ...`:

| Command | What it does |
|---|---|
| `list` | registrations, live sessions, refused handshakes |
| `prove [<canary>] [--wait 600]` | wait for a session (silently, up to `--wait` seconds), then the four proofs, with an evidence directory; no canary = the baked default |
| `watch` | prove every new session as it arrives |
| `queue [<canary>] --py file.py` | sign and send your own task. The path is inside the `c2` container: `docker compose cp file.py c2:/tmp/` first |
| `shell [<canary>] [--sid]` | interactive console on a live session: each line is a signed py task (a few seconds round-trip), namespace persists; `!cmd` = shell command |
| `results [<canary>]` | task output |
| `timeline [<canary>]` | everything the server saw for this canary, as JSON |
| `register <canary> [--ttl 12h]` | optional: pin strict rules (own ttl, default one handshake); unregistered canaries are auto-registered on first use |

Evidence lives in the `state` volume: `docker compose cp c2:/state/results ./results`.
