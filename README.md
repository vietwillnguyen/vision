# vision

Visio pendant - a wearable camera that records your day and turns it into a nightly highlight reel.

**Design specs:** [`2026-07-04-visio-pendant-design.md`](docs/superpowers/specs/2026-07-04-visio-pendant-design.md), [`2026-07-20-wifi-reonboard-qr-screen-design.md`](docs/superpowers/specs/2026-07-20-wifi-reonboard-qr-screen-design.md), [`2026-07-21-visio-device-provisioning-design.md`](docs/superpowers/specs/2026-07-21-visio-device-provisioning-design.md), [`2026-11-19-visio-device-pairing-design.md`](docs/superpowers/specs/2026-11-19-visio-device-pairing-design.md) (all under `docs/superpowers/specs/`)
**Roadmap:** [`docs/superpowers/plans/2026-07-04-visio-epics-overview.md`](docs/superpowers/plans/2026-07-04-visio-epics-overview.md)

## Repository layout

```
supabase/            -- Epic 0: Postgres migrations, pgTAP tests, local stack config
  migrations/        -- schema, RLS policies, storage buckets
  tests/database/    -- pgTAP test suites run via `supabase test db`
firmware/            -- Epic 1: visio-recorder Python systemd daemon
  visio_recorder/    -- battery, LED, muxer, upload queue, uploader, wifi/device onboarding, recording loop
  tests/             -- pytest suite (fakes for every hardware/network Protocol)
  systemd/           -- installable systemd unit and the polkit rule that lets it power off
pipeline/            -- Epic 2: nightly cloud AI pipeline (Python package)
  pipeline/          -- ingestion, scoring, selection, assembly, delivery stages,
                        nightly orchestrator + `python -m pipeline` entrypoint
  pipeline/adapters/ -- real Supabase/LiteLLM/Expo/FFmpeg clients (wired only in __main__)
  tests/             -- pytest suites run via `uv run --extra dev pytest`
app/                 -- Epic 3: React Native (Expo) mobile companion app
  src/logic/         -- pure TypeScript calculation (no React imports)
  src/hooks/         -- Supabase data hooks (client injected for testing)
  src/containers/    -- wires hooks to presentational screens/components
  src/screens/       -- presentational screens (props in, JSX out)
  src/components/    -- presentational components (timeline, segment preview, reel player)
  src/theme.ts       -- shared dark theme for StyleSheet styling
  src/generated/     -- generated Supabase schema types (`npm run gen:types`)
  src/types.ts       -- hand-written camelCase domain types the rows map into
  __tests__/         -- Jest suites run via `npm test`
integration/         -- Epic 5: cross-service integration suite (Python package)
  tests/             -- pytest suites running firmware's and pipeline's real code
                        against each other, and against a live local Supabase
docs/
  superpowers/
    specs/           -- approved design specs (rendered by docs/ARCHITECTURE.html)
    plans/           -- executable implementation plans (one per epic)
```

All three software subsystems (Epics 1-3) are implemented, including the Epic 5 device/UI wiring deferred by each plan's Handoff section: the pipeline's nightly orchestrator (issue #5), the firmware's daemon glue (issue #7), and the app's screen wiring (issue #8).

## Architecture doc

[`docs/ARCHITECTURE.html`](docs/ARCHITECTURE.html) is a living, visual rendering of the design specs - open it directly in a browser.
It is generated from every spec under `docs/superpowers/specs/`; edit the specs, then see [`docs/architecture-regeneration.md`](docs/architecture-regeneration.md) to regenerate the page.
The page embeds one `<!-- source-sha256: <hash>  <spec path> -->` comment per spec it renders, and a pre-commit hook blocks any commit that changes a spec without updating that spec's line - run this once per clone (worktrees share it):

```sh
git config core.hooksPath scripts/hooks
```

The hook's own suite is [`scripts/hooks/tests/test-pre-commit.sh`](scripts/hooks/tests/test-pre-commit.sh) (plain `git` + `sha256sum`, no test framework); [`.github/workflows/hooks.yml`](.github/workflows/hooks.yml) runs it on every PR and also re-verifies the committed manifest against the specs on disk.

## Continuous integration

Every pull request targeting `main`, and every push to `main`, is gated by the workflows below.
They are split by what each needs to run, so a red check points at one thing.
All three also carry a `workflow_dispatch` trigger, which exists for [`dependabot-relock.yml`](.github/workflows/dependabot-relock.yml) below rather than for manual use:

- [`tests.yml`](.github/workflows/tests.yml) - the subsystem test suites (the `firmware`, `pipeline`, `integration`, and `app` jobs) plus the pgTAP database contract, and a `ci-scripts` job that runs the stubbed suites for [`scripts/ci/`](scripts/ci) (a stub `docker` for the image cache, a stub `uv` and a local bare remote for the Dependabot relock). Needs Docker and a live local Supabase instance, so it is the slowest gate.
- [`lint.yml`](.github/workflows/lint.yml) - `ruff check`, `ruff format --check`, and `mypy` on the Python packages, plus `npm run lint` (eslint), `npm run format:check` (Prettier), and `npm run typecheck` (`tsc --noEmit`) on the app. Needs neither Docker nor Supabase, so it fails fast and independently of the suites above; see [Lint, format, and type-check](#lint-format-and-type-check). Type-checking is the one thing this split does not separate: `tsc --noEmit` runs here and in `tests.yml`, so a type error reddens both checks.
- [`hooks.yml`](.github/workflows/hooks.yml) - the pre-commit architecture-sync guard's own suite, plus a re-check that the committed `source-sha256` manifest still matches every spec on disk (drift landed via `--no-verify` is invisible to the hook itself); see [Architecture doc](#architecture-doc) above.

The firmware and pipeline jobs run `uv run --locked --extra dev pytest` on Python 3.11 - the floor all three packages declare (`requires-python = ">=3.11"`), so CI gates the oldest interpreter the firmware supports rather than the Python 3.13 the device's Raspberry Pi OS trixie ships; `--locked` enforces the committed `uv.lock`.
The app job runs `npm ci`, a regeneration check on the committed database types (see [Generated database types](#generated-database-types)), `npx tsc --noEmit`, and `npx jest --ci` on Node 22.
The `npm ci` step raises npm's fetch retries to 5 with 10-60s backoff to ride out transient registry failures ([#12](https://github.com/vietwillnguyen/vision/issues/12)); the settings are scoped to that step's env rather than a committed `.npmrc`, so local `npm install` keeps npm defaults.
The integration job additionally runs a `Run pgTAP database tests` step - `supabase test db` against the local Supabase instance that job already starts - gating the database contract (RLS policies, table grants, and storage bucket policies) defined by the nine suites in [`supabase/tests/database/`](supabase/tests/database).
It is a step inside that job rather than a job of its own because the suites finish in about a second, so a dedicated job would spend a third `supabase start` to save nothing, and because a new job would have to be added as a required status check in branch protection before it actually gated anything, whereas a step inherits the existing job's protection immediately.
The step runs before the pytest step: each suite wraps itself in `begin`/`rollback`, so it leaves the freshly migrated database untouched for the tests that follow.
The Supabase CLI is pinned through the workflow-level `SUPABASE_CLI_VERSION` env var rather than `version: latest`, so CI cannot change underneath a commit; Dependabot bumps action refs but not action inputs, so that pin is a manual bump.
Bump [`.github/supabase-images.txt`](.github/supabase-images.txt) in the same PR: the jobs that start Supabase load exactly those images through [`.github/actions/supabase-images`](.github/actions/supabase-images/action.yml) (from the Actions cache, or seeded from Supabase's GHCR mirror on a miss), then block `public.ecr.aws`, whose anonymous rate limits shared runners kept hitting, along with the `ghcr.io` and Docker Hub fallbacks the CLI tries next, so a stale list fails CI loudly instead of pulling.

[`nightly-reel.yml`](.github/workflows/nightly-reel.yml) is not a gate - it is the scheduled pipeline run.

[`dependabot-relock.yml`](.github/workflows/dependabot-relock.yml) is not a gate either - it repairs a coupling the gates above can only report.
`integration/pyproject.toml` declares `../firmware` and `../pipeline` as `[tool.uv.sources]` path dependencies and `integration/uv.lock` records their `requires-dist` metadata verbatim, so a bump to either sibling's `pyproject.toml` leaves the integration lock stale and the integration jobs' `uv run --locked` refuses to run; Dependabot relocks only the directory it bumps, so [#79](https://github.com/vietwillnguyen/vision/pull/79) and [#81](https://github.com/vietwillnguyen/vision/pull/81) both arrived red and were relocked by hand in [#90](https://github.com/vietwillnguyen/vision/pull/90).
This workflow does that relock on Dependabot's `firmware/` and `pipeline/` pull requests and pushes the commit back to the branch, then dispatches the three gating workflows on it.
That second half is not optional: a push made with `GITHUB_TOKEN` creates no workflow run, so the relocked head would otherwise carry no checks at all, and `workflow_dispatch` is one of the two events that always creates a run even when `GITHUB_TOKEN` triggers it.
The workflow's header comment carries the rest - why the one job in this repo that runs with a write token can be trusted with it, what the dispatched runs do differently from the pull request's own, and what only a real Dependabot pull request can settle.

## Lint, format, and type-check

[`.github/workflows/lint.yml`](.github/workflows/lint.yml) gates the same commands on every pull request targeting `main` and every push to `main`.
It needs neither Docker nor a Supabase instance.

Python uses [ruff](https://docs.astral.sh/ruff/) for both linting and formatting (it replaces black, flake8, and isort) and [mypy](https://mypy.readthedocs.io/) for type checking.
The rule set is shared: the repo-root [`ruff.toml`](ruff.toml) holds it, and each package's `pyproject.toml` extends it.
Run all three from any of `firmware/`, `pipeline/`, or `integration/`:

```bash
uv run --extra dev ruff check .           # lint
uv run --extra dev ruff check --fix .     # lint, fixing what is auto-fixable
uv run --extra dev ruff format .          # format (--check to verify only)
uv run --extra dev mypy                   # type-check (paths come from pyproject.toml)
```

The app uses ESLint with [`eslint-config-expo`](https://docs.expo.dev/guides/using-eslint/), [Prettier](https://prettier.io/) for formatting, and `tsc`.
`eslint-config-prettier` turns off the ESLint rules that would fight Prettier, so ESLint owns correctness and Prettier owns layout; `src/generated/` is excluded because it is regenerated by `npm run gen:types`.

```bash
cd app
npm run lint           # eslint, warnings included (--max-warnings 0)
npm run lint -- --fix
npm run format         # prettier --write .
npm run format:check   # prettier --check . (what CI runs)
npm run typecheck      # tsc --noEmit
```

## Supabase foundation (Epic 0)

The shared database contract every other subsystem codes against:

- Tables: `devices`, `device_status`, `segments`, `reels`, `score_weights` (score weight defaults 0.4/0.3/0.2), and (added post-Epic-0 for issue #5) `pipeline_dlq`, the nightly pipeline's service_role-only dead-letter queue; `reels` is unique on `(device_id, date)` so same-day pipeline re-runs upsert.
- `devices.push_token` (nullable) stores the mobile app's Expo push token for nightly reel notifications.
- Row-level security on every table: rows are visible only to the owning user (`auth.uid()` matched directly or via the owning device's `user_id`).
- Device pairing (migration `20261119120000_device_pairing.sql`, [design](docs/superpowers/specs/2026-11-19-visio-device-pairing-design.md)): each pendant signs in as its own anonymous auth user, linked by `devices.device_user_id`, by claiming a one-time pairing code the owner's app makes (`create_pairing_code`, `claim_pairing`, `unpair_device`).
  The paired pendant writes only its device's `device_status` row and its `segments/{device_id}/` folder; the owner reads.
  Permission checks live in two helpers, `private.owned_device_ids()` and `private.paired_device_id()`, and a daily `pg_cron` job deletes unlinked anonymous users.
  The local stack enables anonymous sign-ins; the hosted project needs "Allow anonymous sign-ins" turned on by hand, with CAPTCHA off.
- Private `segments` and `reels` storage buckets keyed on the `{device_id}/` path prefix: the owner reads both, the paired pendant uploads into `segments` and reads back only its own uploads.
  Both cap objects at 50 MiB (`file_size_limit`, migration `20261116120000_cap_bucket_file_size.sql`), the hosted free plan's limit; `config.toml`'s `[storage] file_size_limit` alone is not enforced by the local storage container.
- Table privileges are granted explicitly: `service_role` gets full DML, `authenticated` gets select everywhere, update on `devices (name, push_token)` and delete on `devices`, writes on `score_weights` (refused for anonymous users), `segments.user_feedback`, and insert/update on `device_status`, which the policies give only to the paired pendant - the firmware daemon never holds a `service_role` key. Nobody inserts `devices` directly: `claim_pairing` creates the row. The `anon` role gets no grants.

### Local development

Requires the [Supabase CLI](https://supabase.com/docs/guides/local-development) (2.x) and Docker.

```bash
supabase start      # start the local stack
supabase db reset   # recreate the database from migrations
supabase test db    # run the pgTAP test suites
```

Any migration that changes the `public` schema must be followed by a regeneration of the committed schema artifacts - see [Generated database types](#generated-database-types); CI fails on drift.

The stack `supabase start` boots is trimmed: Studio, analytics, the edge runtime, and vector storage are disabled in [`supabase/config.toml`](supabase/config.toml), each with an inline comment recording why it is unused here.
Flip `[studio]` back on locally if you want the table editor.

## Firmware (Epic 1)

**Plan:** [`docs/superpowers/plans/2026-07-04-visio-firmware.md`](docs/superpowers/plans/2026-07-04-visio-firmware.md)

The `visio-recorder` Python systemd daemon: boot-time battery check, WiFi onboarding and pairing via QR code (the pendant gets its own anonymous login by claiming a one-time code), rolling H.264-to-MP4 segment capture (one minute by default, sized to fit the 50 MiB upload limit) and upload, an LED state machine, and per-segment `device_status` reporting.
The manual flag marker (`FLAG_YYYYMMDD_HHMMSS.marker`, `flag_button.py`) is wired to a GPIO 17 button press in `main()`, and is local-first: a debounced press writes the marker, fsyncs it and the queue directory, asks `LedController` for a 150 ms magenta acknowledgement blink, and only then hands the path to a dedicated flag-upload worker thread.
That worker uploads it immediately and, on failure, retries it in process on the same backoff segments use, with the next boot's flush as the backstop.
It is the only thing that ever uploads a marker: the segment upload worker asks it for a flush before any segment reaches storage, so a day's footage never arrives ahead of its flags.
Every hardware or network boundary (PiJuice, GPIO, WS2812B LEDs, `ffmpeg`/`rpicam-vid`, Supabase) is a small `Protocol` with a fake used in tests; `daemon.py` is the only module that wires real implementations together.
On boot it runs the battery/LED startup sequence, then the pairing gate: an unpaired pendant scans a QR code (writing a NetworkManager keyfile and saving the pairing code), activates the NetworkManager connection (`nmcli connection reload` + `up`, retried best-effort on restart boots), signs in anonymously and claims the code; a paired one sets its saved session, and returns to scanning if that login was revoked in the app. It then flushes any queued uploads left over from a previous run, recovers captures an unclean stop left behind, then starts the per-segment `rpicam-vid` capture loop with the flag-button listener and a background upload worker with real disk-usage stats.
That worker also retries whatever is still queued while the daemon runs, so a segment whose upload failed does not wait for the next boot: while segments are queued it blocks on its work queue only until a retry deadline, which a new segment does not restart, and retries the queue whenever that deadline passes.
Each deadline is armed from a backoff that doubles per consecutive failure from 30 s up to a 480 s cap, driven by the same counter as the Critical LED, so three failures in a row - a segment's or a retry's - still turn the LED red until something reaches storage.
A stopping worker starts no round, and a round that tries no file leaves the counter and the LED alone.
Configuration is read from environment variables via the systemd unit's `EnvironmentFile=/etc/visio-recorder.env` (template: `firmware/visio-recorder.env.example`): `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `VISIO_DATA_DIR`, `VISIO_VIDEO_WIDTH` (1280), `VISIO_VIDEO_HEIGHT` (720), `VISIO_FRAMERATE` (30), `VISIO_VIDEO_BITRATE` (4000000 bps), `VISIO_MAX_UPLOAD_BYTES` (52428800, the hosted free plan's per-file limit), and `VISIO_SEGMENT_DURATION_MS` (derived from the bitrate and upload limit when unset: 60000 at the defaults).
Audio: `VISIO_AUDIO` (`on`, or `off` to record video only without probing), `VISIO_AUDIO_DEVICE` (`visio_mic`, an ALSA PCM) and `VISIO_AUDIO_BITRATE` (64000).
With audio on, the daemon opens the ALSA device at startup and, if it opens, records each segment with `rpicam-vid --codec libav --libav-audio --audio-source alsa` to MPEG-TS and remuxes it to MP4; if it does not, it logs a warning and records video only, and `device_status.audio_active` says which.
The INMP441 I2S microphone needs `dtoverlay=adau7002-simple` in `/boot/firmware/config.txt` and [`firmware/alsa/visio-mic.conf`](firmware/alsa/visio-mic.conf) as `/etc/asound.conf`, wired SCK to GPIO 18, WS to GPIO 19, SD to GPIO 20 and L/R to GND; the status LED must already be on GPIO 10 (see below), since GPIO 18 was its old pin.
See the design spec's [Audio Capture](docs/superpowers/specs/2026-07-04-visio-pendant-design.md#audio-capture-as-built) section for wiring, setup and the bench measurements still needed.
Segments over the upload limit are split with `ffmpeg -c copy` before upload, and one that cannot be split is moved to `rejected/` and counted in `device_status.segments_rejected` instead of being retried forever; the [Segment Size Contract](docs/superpowers/specs/2026-07-04-visio-pendant-design.md#segment-size-contract) has the numbers.
To measure real segment size on the Pi: `rpicam-vid -t 60000 --width 1280 --height 720 --framerate 30 --bitrate 4000000 --codec h264 -n -o /tmp/size-test.h264 && ls -l /tmp/size-test.h264`.
Device prerequisites beyond this project's `uv.lock`: `apt install zbar-tools` for QR decoding, plus the `pijuice`, `python3-spidev`, and `python3-gpiozero` system packages for the battery, LED, and flag-button drivers on the Pi.
The status LED is a WS2812B driven over SPI0 MOSI (GPIO 10), so the device needs `dtparam=spi=on` and `core_freq_fixed=1` in `/boot/firmware/config.txt`, and the daemon's user needs the `spi` group; GPIO 18-21 stay free for an I2S microphone.
The pendant spec's "GPIO Pin Map" and "LED driver" sections have the wiring and the SPI timing.

### Local development

Requires Python 3.11+ and [`uv`](https://docs.astral.sh/uv/). The committed `uv.lock` is the reproducibility contract for firmware deployed to devices.

```bash
cd firmware
uv sync --extra dev   # install dependencies from uv.lock
uv run pytest         # run the test suite
```

### Device access over Tailscale

A provisioned pendant is a mobile device: over one day it joins a home router, a travel router, and cafe WiFi, so its LAN address is a new DHCP lease to hunt for every time and any address written down goes stale.
[Tailscale](https://tailscale.com/) gives the Pi one name and one address that follow it across all of them, so the same `ssh` command keeps working no matter which network it is currently on.
The device runs Raspberry Pi OS trixie (Debian 13); every command below assumes that.

Install Tailscale on the device *after* provisioning has completed - it needs a working network connection first, and the login step needs a browser once:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --hostname <device-hostname>
```

`tailscale up` prints a login URL; open it in a browser on any machine (the Pi is headless) to authenticate the device into the tailnet.
That is a one-time step - the installer enables `tailscaled` as a system service and the node key survives reboots.

#### SSH over the tailnet

Two mechanisms, not mutually exclusive:

- **Tailscale SSH** - `sudo tailscale set --ssh` (or pass `--ssh` to the initial `tailscale up`).
  `tailscaled` then answers SSH on the tailnet interface itself and authorizes by tailnet identity, so no key has to exist on the device.
  Access is governed by the tailnet's ACL policy, which needs an `ssh` rule covering the device before connections are accepted.
- **Ordinary key-based SSH** - unchanged, just reached over the tailnet address.
  Raspberry Pi OS Lite ships `sshd` but leaves it disabled unless the imager enabled it, so this path assumes SSH was turned on at flash time in the imager's advanced options, with the workstation's public key installed in `~<user>/.ssh/authorized_keys`.
  On an image flashed without it, use Tailscale SSH instead - `tailscaled` answers on the tailnet interface whether or not `sshd` is running.

Use key auth (or Tailscale SSH) and keep password authentication off - a pendant that roams onto untrusted networks should never accept a password.
Prove the login that has to carry you afterwards *before* changing anything, because once the drop-in below takes effect a missing key means no way back in over SSH.
The hazard is real: the Raspberry Pi imager offers a password and a public key independently, so an image flashed with a password and no key is an ordinary case, and turning passwords off on one locks the account out at the next login.
From the workstation - already on the same tailnet, which is what makes `<device-hostname>` resolve at all; see "Connecting from a workstation" below - in a second terminal, pinned to public key so no interactive method can make the test pass on its behalf:

```bash
ssh -o PreferredAuthentications=publickey -o PubkeyAuthentication=yes <user>@<device-hostname>
```

If that does not succeed, do not write the drop-in at all, and read which failure it is before fixing anything.
`Could not resolve hostname` is not an authentication failure - the workstation is not on the tailnet yet, or MagicDNS is off - so settle that first.
`Connection refused` on a name that does resolve is not an authentication failure either - MagicDNS answers whether or not a daemon is listening - so this is the Lite image above with `sshd` never enabled: turn SSH on at the device or use Tailscale SSH, since no key helps a daemon that is not running.
A hang or timeout rather than a refusal points at reachability instead: MagicDNS resolves from the netmap, which carries nodes registered in the tailnet but not currently online, so a pendant that is asleep, off, or off the network still resolves and simply never answers - `tailscale status` lists it as offline rather than omitting it, and reachability has to be settled before touching `sshd` at all.
A connection that is accepted and a login that is then refused is the missing-key case: install the workstation's public key into `~<user>/.ssh/authorized_keys` (`~<user>/.ssh` mode 0700, `authorized_keys` 0600), or enable Tailscale SSH.
Whichever it is, come back only once a public-key or Tailscale SSH login has actually succeeded.
On the Tailscale SSH path the equivalent proof is that a plain `ssh <user>@<device-hostname>` over the tailnet is answered by `tailscaled`.

With that login proven, pin the setting off.
It starts on: OpenSSH's built-in default for `PasswordAuthentication` is `yes` and the main `sshd_config` ships that line commented out, so a stock image answers `sudo sshd -T | grep -i passwordauthentication` with `passwordauthentication yes`.
`/etc/ssh/sshd_config` pulls in `/etc/ssh/sshd_config.d/` with an `Include /etc/ssh/sshd_config.d/*.conf` near the top of the file, so use a drop-in there rather than editing the main file.
Unlike `sysctl.d` or `apt.conf.d`, `sshd_config` keeps the *first* value obtained for each keyword and the include glob expands in lexical order, so the name has to sort ahead of anything already in that directory that sets the keyword - a `99-` prefix would be read after such a file and sit inert, while `01-` wins whatever else the directory happens to hold:

```bash
printf 'PasswordAuthentication no\nKbdInteractiveAuthentication no\n' \
  | sudo tee /etc/ssh/sshd_config.d/01-visio-no-passwords.conf
```

Syntax-check it, then confirm what the files on disk now resolve to:

```bash
sudo sshd -t                                      # silent on success
sudo sshd -T | grep -i passwordauthentication     # expect: passwordauthentication no
```

`sshd -T` parses the config files from disk rather than querying the running process, so it proves the drop-in is included and that no earlier-sorting file beat it to the keyword - not that the live daemon has loaded it.
The `sshd` already listening keeps the config it started with, so apply the change by rebooting the device (`sudo reboot`), which starts a fresh `sshd` under whichever unit - `ssh.service` or `ssh.socket` - the host uses, with no need to tell the two apart.

Then check the live daemon from the workstation with a password-only attempt, which must be refused:

```bash
ssh -o PreferredAuthentications=password,keyboard-interactive -o PubkeyAuthentication=no <user>@<device-hostname>
# expect: Permission denied (publickey).
```

On the Tailscale SSH path `tailscaled` answers this connection instead of `sshd`, so the test does not exercise the drop-in there.

#### Connecting from a workstation

Install Tailscale on the workstation and log it into the same tailnet, then:

```bash
tailscale status                # lists tailnet nodes; the pendant appears under its hostname
ssh <user>@<device-hostname>
```

With MagicDNS enabled (the default), both the short hostname and `<device-hostname>.<tailnet>.ts.net` resolve directly, so the `100.x.y.z` address in `tailscale status` is never needed by hand.

#### Raspberry Pi Connect as the fallback

When the tailnet is unreachable - `tailscaled` wedged, the device on a network that blocks it - [Raspberry Pi Connect](https://www.raspberrypi.com/documentation/services/connect.html) provides a browser shell out of band.
Set it up while the device is still reachable, right after `tailscale up` succeeds: the steps below need a shell on the device, which is exactly what is gone once the fallback is wanted.

```bash
sudo apt update && sudo apt install rpi-connect-lite   # headless variant: remote shell, no screen sharing
rpi-connect on                                         # as <user>, not root
rpi-connect signin                                     # prints a link to associate the device
sudo loginctl enable-linger <user>
```

The lingering step is the non-obvious one: `rpi-connect` is a *user* systemd service, and systemd tears a user manager down when that user's last session ends, so without it the device stops answering as soon as the setup session closes and never comes back at boot.
`enable-linger` is what starts the user manager at boot and keeps it running with nobody logged in.

#### Troubleshooting

- **Device absent from `tailscale status`.** Get a shell via Raspberry Pi Connect and check the daemon: `sudo systemctl status tailscaled`, `sudo journalctl -u tailscaled -n 50`.
  If it is running but logged out, re-run `sudo tailscale up` with the same flags used originally - including `--ssh` if Tailscale SSH was enabled that way, since `tailscale up` applies the whole preference set rather than only the flags named - and complete the browser login.
  Also confirm the node was not expired or removed in the tailnet admin console - key expiry looks identical to a dead device from the workstation side.
- **Key rejected.** With Tailscale SSH, keys are irrelevant and a rejection is an ACL gap - check that the tailnet policy grants the connecting user an `ssh` rule to the device, and that `<user>` names an account that actually exists on the Pi.
  With ordinary SSH, `ssh -v <user>@<device-hostname>` shows which key was offered; verify `~<user>/.ssh` is mode 0700 and `authorized_keys` 0600, since `sshd` ignores group- or world-writable files without saying so on the client.
- **Device reachable but not recording.** The tailnet says nothing about the daemon.
  On the device, `systemctl status visio-recorder` and `journalctl -u visio-recorder -n 100` show why it stopped.

## Cloud AI pipeline (Epic 2)

The unit-tested core of the nightly job that turns a day's segments into a highlight reel.
Every stage is a pure function or takes an injectable client `Protocol`, so the test suite never calls a real LLM or Expo; the only real FFmpeg calls are the media adapter tests in `pipeline/tests/test_ffmpeg_media_live.py`, which skip when `ffmpeg`/`ffprobe` are not on `PATH`:

- Ingestion (`pipeline/ingestion.py`): builds `segments` rows from storage object keys (`YYYYMMDD_HHMMSS.mp4`) with each file's ffprobe-measured length (see the design spec's [Segment Duration Contract](docs/superpowers/specs/2026-07-04-visio-pendant-design.md#segment-duration-contract)) and applies manual flag markers (`FLAG_YYYYMMDD_HHMMSS.marker`). Unparseable or out-of-device-prefix keys are returned as rejects, and markers matching no segment window as unmatched, for DLQ-style retry by the orchestrator.
- Scoring (`pipeline/scoring/`): audio activity from transcription features, motion intensity from frame diffs (low-motion segments skip vision scoring as a cost gate), and scene novelty from a vision LLM routed through LiteLLM (Claude Haiku default, `json_schema` structured outputs). Combined by the composite formula: weighted sum (default weights 0.4/0.3/0.2), times 1.5 when manually flagged.
  A segment with no audio stream (a pendant without a working microphone) scores as silence without a transcriber call, so the audio term only counts for segments with a microphone track.
- Selection (`pipeline/selection/`): fills a 90s target with 15s clips, always includes manually flagged segments, and never places two same-location clips back to back.
- Assembly (`pipeline/assembly/`): builds the FFmpeg trim and concat commands (720p, optional vintage filter); when any selected clip has audio, every clip gets a mono 48 kHz AAC track (silence for video-only clips) so the concatenated reel's audio stays in sync.
- Delivery (`pipeline/delivery/`): Expo push notification when the reel is ready.

The nightly orchestrator (`pipeline/orchestrator.py`) wires these stages per device against injectable boundaries, with real adapters in `pipeline/adapters/` (Supabase tables + storage via the service_role key, LiteLLM vision and Whisper transcription, Expo push, FFmpeg media probing).
Rejected keys and unmatched flag markers land in the `pipeline_dlq` table for nightly retry with attempt counts; a key that exhausts its retries is escalated and the device owner is notified (issue #5's DLQ policy).
It runs as the [`nightly-reel`](.github/workflows/nightly-reel.yml) GitHub Actions workflow (nightly cron, or `workflow_dispatch` with an optional `day` input for the Epic 5 manual trigger), and locally as `uv run python -m pipeline [--day YYYY-MM-DD]` with `SUPABASE_URL` and `SUPABASE_SERVICE_ROLE_KEY` set, plus the LiteLLM provider keys for the configured models (`ANTHROPIC_API_KEY` for vision, `OPENAI_API_KEY` for Whisper transcription; optional overrides: `VISIO_VISION_MODEL`, `VISIO_TRANSCRIPTION_MODEL`, `VISIO_TARGET_DURATION_SEC`, `VISIO_VINTAGE`; template: `pipeline/.env.example`).

### Local development

Requires Python 3.11+ and [uv](https://docs.astral.sh/uv/).

```bash
cd pipeline
uv run --extra dev pytest   # run the unit test suite
```

## Mobile companion app (Epic 3 + Epic 5 screen wiring)

The React Native (Expo, TypeScript) app: a bottom tab navigator (`@react-navigation/bottom-tabs`) composing Today's Reel, Raw Footage, Device, and Archive behind real Supabase Auth (sign-in, session restore, and `@react-native-async-storage/async-storage` session persistence), backed by `src/logic/` calculation, `src/hooks/` data fetching, and `src/containers/` wiring the two together to presentational screens/components.

- Strict layering: `src/logic/` is pure TypeScript with zero React imports; hooks take an injected `VisionClient` (the schema-typed `SupabaseClient<Database>`, see [Generated database types](#generated-database-types)) as their first parameter (tested with a fake client, never a real network call, and never imported as a module-level singleton outside `App.tsx` and `src/lib/supabase.ts`); `src/containers/` wire hooks to presentational screens/components.
- Video playback uses `expo-video` (registered as a config plugin in `app.json`), not the deprecated `expo-av`; timeline thumbnails are generated and cached per-segment via `expo-video-thumbnails`.
- `useDeviceStatus` exposes a discriminated `loading | error | ready` state and a `subscribe()` status callback so realtime channel errors (`CHANNEL_ERROR`/`TIMED_OUT`/`CLOSED`) surface as a stale banner instead of silently-stale data.
- Archive heat-map ranges are normalized to UTC midnight via `src/logic/dates.ts` (30-day inclusive range), avoiding the off-by-one the original plan's Handoff section warned about for users west of UTC.
- Styling uses `StyleSheet` with a shared dark theme (`src/theme.ts`) and an `accessibilityLabel` on every interactive element.
- The Device tab nests a `@react-navigation/native-stack` (`DeviceStack`): the Re-onboard button navigates to a form + QR screen (`react-native-qrcode-svg`/`react-native-svg`) that calls `rpc('create_pairing_code')` and encodes payload v2, `{v: 2, ssid, password, pairing_code}`, the shape firmware's `parse_onboarding_qr_payload` accepts; it reports "Pendant paired" once the pendant claims the code, or offers a new code when it expires.
  The tab also has "Remove device" (revokes the pendant's login, keeps the device and footage), and shows "Not paired" with a "Pair pendant" button afterwards.
  An account with no device sees "Set up your Visio", which runs the same pairing with no device id.
- Out of scope for this wiring pass (tracked separately, not silently dropped): the regenerate bottom sheet (`validateRegenerateRequest` has no backend consumer yet).
- The Supabase client reads `EXPO_PUBLIC_SUPABASE_URL` and `EXPO_PUBLIC_SUPABASE_ANON_KEY` from `app/.env` (gitignored; template: `app/.env.example`).
- Native-only modules with no web implementation (`expo-video-thumbnails`, `expo-file-system`'s `File`/`Paths`, `expo-media-library`) are wrapped in `src/lib/videoThumbnails.{ts,web.ts}` and `src/lib/mediaSave.{ts,web.ts}` - Metro resolves the `.web.ts` variant (an `isAvailable: false` stub) on web instead of the native file, so the web bundle never evaluates a native-only import. `react-native-web`/`react-dom` are `devDependencies`, used only for local web preview; CI runs `npx expo export --platform web` as a smoke check so a reintroduced top-level native import fails the build instead of only being catchable by a manual web run.

### Local development

```bash
cd app
npm install           # install dependencies
npm test              # run the Jest test suites
npx expo start        # launch the Expo dev server
npx expo start --web  # preview in a browser (layout/styling only - no native video playback)
```

Lint and type-check commands are in [Lint, format, and type-check](#lint-format-and-type-check).

### Generated database types

`app/src/generated/database.ts` is generated by `supabase gen types typescript` and committed.
`src/lib/supabase.ts` builds the client as `createClient<Database>(...)`, so every `.from(...).select(...)` in the app resolves to the real column list - names and nullability included - and a query the schema cannot answer is a compile error rather than a runtime surprise.

Generated snake_case row shapes stop at the data-access edge: the hooks map them into the hand-written camelCase domain types in `src/types.ts` (`Segment`, `Reel`, `DeviceStatus`), so no component or hook signature mentions a column name.

Regenerate after any migration:

```bash
cd app && npm run gen:types    # wraps scripts/gen-db-types.sh; needs Docker and psql
```

That one command writes both generated artifacts from a live local Supabase instance: the TypeScript types above, and `integration/tests/fixtures/public_schema.json`, the `information_schema` dump the Python row-shape contract test reads (generated TypeScript does nothing for `pipeline/`).
It starts and stops the stack itself, or reuses a running one after applying any migrations that stack is missing.
The `app` job in [`tests.yml`](.github/workflows/tests.yml) re-runs it against the instance it has already started and fails on any diff, so a migration cannot land without a regeneration.

## Cross-service integration suite (Epic 5)

A fourth Python package whose tests run each subsystem's *real* code against the others, rather than against each subsystem's private fakes: firmware's marker/segment writers against pipeline's parsers, pipeline's real row shapes against the generated schema fixture, and pipeline's real `SupabaseStore` plus firmware's real uploader against a live local Supabase instance for the RLS and storage-ingestion handoffs.
Tests that need a live instance skip themselves when the `SUPABASE_*` env vars are unset, so the suite is runnable without Docker.
`.github/workflows/tests.yml`'s `integration` job starts a real Supabase instance, so those tests actually run (not skip) on every PR.

See [`integration/README.md`](integration/README.md) for what each test file proves and why, including the one integration test that lives in the `app` package instead (Realtime channel-error handling).

### Local development

Requires Python 3.11+ and [`uv`](https://docs.astral.sh/uv/).

```bash
cd integration
uv sync --extra dev   # install dependencies from uv.lock
uv run pytest         # run the suite (live-Supabase tests skip without SUPABASE_* set)
```
