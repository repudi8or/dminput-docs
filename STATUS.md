# DMInput — Project Status

**Date:** December 17, 2026

## Overview

DMInput (`com.repudi8or.dminput`) is an Android utility that turns your phone's touchscreen into a trackpad and voice-input controller for Desktop Mode sessions running on an external display.

- **App repo:** `repudi8or/dminput` (local: `/Users/bmeehan/repos/dminput`)
- **Docs repo:** `repudi8or/dminput-docs` (local: `/Users/bmeehan/repos/dminput-docs`) — this repo

## Play Store

| Field | Value |
|-------|-------|
| App ID | `4976244161249250640` |
| Developer Account ID | `8649672652466282850` |
| Active Edit ID | `07140729027922353687` |
| Package | `com.repudi8or.dminput` |
| Category | Tools |
| Target audience | 18 years and older |
| Content rating | All Other App Types (all questions "No") |
| Ads | No |
| Data safety | No data collected |
| Health features | None |
| Privacy policy | https://repudi8or.github.io/dminput-docs/privacy_policy.html |
| Feedback email | `repudi8or+dminput@gmail.com` |
| Rating email | `repudi8or+dminput@gmail.com` |

## Tracks

| Track | Status | VersionCode | Notes |
|-------|--------|-------------|-------|
| **Alpha** | Testing (12 testers, pending review) | 1049 | Initial upload (v1000) was reviewed; v1049 pushed via CI |
| **Production** | Not started | — | Blocked on review + closed-testing requirement |

- **Alpha Track ID:** `4700004318619654680`
- **Closed testing:** 12 approved testers in Google Group (`dminput-testers@googlegroups.com`)
- **Reviewer submission:** 14 changes submitted for review on Dec 12, 2026 — pending approval
- **Testers opted-in:** 0 (pending review approval)

## Signing

| Field | Value |
|-------|-------|
| Keystore path | `/Users/bmeehan/keys/dminput-release.keystore` |
| Keystore password | `dminputs3cr3t` (stored in `local.properties`) |
| Key alias | `dminput` |
| Key password | `dminputs3cr3t` (stored in `local.properties`) |
| Service account | `dminput-ci-publisher@dminput-publishing.iam.gserviceaccount.com` |
| GCP project | `dminput-publishing` |
| Service account JSON | `/Users/bmeehan/.config/google-play-developer-mcp/service-account.json` |

## App Config

- **AGP:** 8.7.0
- **Gradle:** 8.14
- **Kotlin:** 2.1.0
- **Play publisher plugin:** 3.13.0
- **compileSdk / targetSdk:** 36
- **defaultToAppBundles:** true
- **Default track:** alpha (overridable with `-PplayTrack=<track-id>`)
- **versionCode:** `1000 + github.run_number` for CI uploads (stays above existing v1000 on alpha)

## CI / CD

### GitHub Actions Workflows

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `ci.yml` | Push to `main` | Runs tests + ktlint + lint + detekt (check job) |
| `release.yml` | Tag push (`v*.*.*`) | Verify (tests + ktlint) → build-release (sign + upload AAB to alpha) |
| `play-promote.yml` | Manual (`workflow_dispatch`) | Promotes from alpha → production (or custom track) |

### CI Infrastructure

- **Runner image:** `catthehacker/ubuntu:act-24.04` (via `.actrc`)
- **Android SDK:** Preinstalled at `/usr/local/lib/android/sdk/` on GitHub Actions runners
- **SDK path in PATH:** `env: PATH:` hardcoded at workflow top level in all three workflows
- **Node:** 24.24.0 at `/opt/acttoolcache/node/24.24.0/x64/bin/` (in act container)
- **Secrets:** Provided via `.env` file for `act` runs locally

### Local CI via `act`

```bash
cd /Users/bmeehan/repos/dminput
act -j build-release --container-architecture linux/amd64
```

- `act` requires `--container-architecture linux/amd64` on Apple Silicon
- `.env` file must contain `gh_pat` for GitHub API access
- `.actrc` maps `ubuntu-latest` and `ubuntu-24.04` to `catthehacker/ubuntu:act-24.04`

### Recent CI Runs

| Run | Workflow | Result |
|-----|----------|--------|
| `49854686725` | `ci.yml` (check) | ✅ Passed (2m35s) |
| `49854686782` | `release.yml` (v1.0.1) | ✅ All jobs green — pushed versionCode 1049 to alpha |

## Git Tags

| Tag | Commit | Notes |
|-----|--------|-------|
| `v1.0.0` | `6f976dc` | Initial release — versionCode 1000 uploaded to alpha |
| `v1.0.1` | `4e5e313` | CI versionCode fix (1000 + run_number) — versionCode 1049 pushed |

## Local Build

A local AAB build was produced:

```
/Users/bmeehan/repos/dminput/app/build/outputs/bundle/release/app-release.aab
```

- 1.4 MB, versionCode 1000
- Build command: `./gradlew bundleRelease`

## Makefile Targets

| Target | Description |
|--------|-------------|
| `make build` | Assemble debug APK |
| `make clean` | Delete all build outputs |
| `make test` | Run JVM unit tests |
| `make lint` | ktlint + Android Lint + detekt |
| `make fmt` | Auto-fix ktlint violations |
| `make check` | Run tests + lint (CI gate) |
| `make encode-keystore` | Base64-encode keystore for `KEYSTORE_BASE64` secret |
| `make push-keystore-secret` | Push encoded keystore to GitHub secret |
| `make install` | Install debug APK on device |
| `make run` | Install and launch MainActivity |
| `make devices` | List connected ADB devices |
| `make emulator` | Start desktop AVD |
| `make desktop-mode` | Enable freeform/desktop windowing |
| `make logcat` | Stream filtered logcat |

## Next Steps

1. **Wait for Google review approval** — 14 changes submitted Dec 12; review pending.
2. **Verify alpha rollout reaches testers** — once approved, confirm 12 testers see the release.
3. **Verify `act -j build-release` works locally** — test that `release.yml` jobs run via `act` on this Mac.
4. **Promote to production** — once the 12-tester / 14-consecutive-day closed-testing requirement is met, use `play-promote.yml` (manual workflow_dispatch) to promote alpha → production.
5. **Add more docs** — expand this repo with architecture notes, API docs, or developer guides as needed.

## Key Paths Reference

| What | Path |
|------|------|
| App repo | `/Users/bmeehan/repos/dminput` |
| Docs repo | `/Users/bmeehan/repos/dminput-docs` |
| Release keystore | `/Users/bmeehan/keys/dminput-release.keystore` |
| Service account JSON | `/Users/bmeehan/.config/google-play-developer-mcp/service-account.json` |
| Privacy policy (HTML) | `docs/privacy_policy.html` (served at GitHub Pages) |
| Privacy policy (MD) | `PRIVACY_POLICY.md` |
| Release AAB (local) | `app/build/outputs/bundle/release/app-release.aab` |
| Act config | `.actrc` |
| Act secrets | `.env` (contains `gh_pat`) |
| Workflows | `.github/workflows/{ci,release,play-promote}.yml` |

## Google Play MCP Notes

- Tool names use dashes: `tools["google-play-developer"].edits_insert`, `.tracks_get`, `.tracks_list`
- `tracks_get` requires `packageName`, `editId`, `track`
- Edit ID `07140729027922353687` is active for store listing edits