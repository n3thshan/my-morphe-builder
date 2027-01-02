# AGENTS.md

Guidance for AI agents working in this repository. Read this before making any changes.

## What this is

**my-morphe-builder** — a personal project by [n3thshan](https://github.com/n3thshan), based on [j-hc/revanced-magisk-module](https://github.com/j-hc/revanced-magisk-module). It builds patched APKs in the cloud with GitHub Actions, using community Morphe patches.

The user is not a developer. **Write and talk in plain, simple English.** Ask questions instead of guessing. Do only what the user asks. Keep answers short.

The user uses **Notesnook**. The user's mom uses **Truecaller**. The user's uncle uses **Facebook**. Everything works today — keep it working.

**Google Photos** was removed on 2026-11-07 and **re-added on 2026-12-04** with [Akash-Sriram/morphe-google-photos](https://github.com/Akash-Sriram/morphe-google-photos) patches, by the user's decision; **switched on 2026-12-27 to [RookieEnough/De-Vanced](https://github.com/RookieEnough/De-Vanced) patches**, also by the user's decision; **switched again on 2027-01-02 to [lokesh-sparrow/loki-patches](https://github.com/lokesh-sparrow/loki-patches)**, also by the user's decision. It installs next to the stock Photos as `com.google.android.apps.photos.loki` (Loki's "Install next to the original" + GmsCore support) and needs MicroG-RE 8+ on the phone.

## The flow

`ci.yml` wakes every day (cron, 16:00 UTC — GitHub may delay it) or by hand → it checks whether anything a patch source ships changed → if so, `build.yml` downloads the stock APKs, patches them, signs them and publishes a new GitHub Release. Only the apps that changed are rebuilt and published; the others are skipped.

Releases contain only the changed apps, and release notes are the changelog. [Obtainium](https://obtainium.imranr.dev/) installs and updates the apps from this repo; the import file is [`obtainium-import.json`](./obtainium-import.json), and every app there has `fallbackToOlderReleases: true` (needed because a release does not always contain all apps).

## Audience and repo status

- The repo is **public** (GPL-3.0 license).
- The user builds apps mainly for personal use ("my personal set of APKs"), published publicly so others may use them too.
- Keep upstream attribution where it already exists; keep the `LICENSE`.
- Don't add template scaffolding, popularity polish, or public-facing docs unless the user asks.

## Hard constraints (do not violate)

1. **arm64-v8a only.** Never introduce other ABIs (no armeabi-v7a, x86, x86_64, multi-AB builds) without explicit approval from the user.
2. **Bundled keystores sign everything.** `ks.keystore` signs the final patched APKs; `ks-p12.keystore` signs the stock merge step. Do not add per-app key management. See "Signing keys" below before touching either file.
3. **APKPure stays the Truecaller, Facebook, Google Photos and Unified Remote source.** Do not remove the `apkpure` download source, the apkeep workflow step, or the `arm64_ok` guard. Keep `apkeep -d apk-pure` as apkeep's only download source. Notesnook uses `official-dlurl`: on 2026-12-04 the user approved switching it to the official GitHub release with a `{version}` placeholder, because the notesnook.com API only serves `latest`/`beta` and cannot serve the patch-compatible version.
4. **`patches-version = "latest"`** is intentional for every app. The user wants all apps up to date — if a source lag is blocking that, **tell the user and let them decide**. Never change a pin or source on your own.
5. **Don't bump app `version`s without checking patch support first.** Verify against the bundle's `patches-list.json` (hxreborn's for Notesnook; heval99/Heval-Morphe-Patches' for Truecaller; HushFacebook's for Facebook; lokesh-sparrow/loki-patches' for Google Photos; mwbra130's for Unified Remote) and check the source serves that version. Loki v3.14.0 supports Google Photos 8.4.0.1038368332 only (not experimental), so `version = "auto"` picks it; only switch to `experimental` if the user asks.
6. **Agent edits files; substantial changes are committed and pushed by the agent itself (2027-01-02, by user decision — asking every time was annoying).** When the user has asked for a change and it is finished and checked (scripts pass `bash -n`, config parses), commit and push to `main` without asking, and say in the final answer what was committed. Substantial = changes how the builder behaves or builds (`config.toml`, `build.sh`/`utils.sh`, workflows) or spans several files (code + docs together). For a tiny edit (a one-line docs/wording fix), or if checks fail, do not push — leave it for the user and say so. Never force-push. No `git remote` changes. No `gh` calls (there is no `gh` here).
7. **Don't add apps without asking.** Only the apps in "Current apps" are approved. See "Adding an app" for the procedure if the user says yes.
8. **Download sources** are only the ones already in `config.toml`/`utils.sh` (`official-dlurl`, `apkpure-dlurl`, `direct-dlurl`, `archive-dlurl`, `apkmirror-dlurl`). No scraped or unofficial sources without the user's say-so.
9. **Google Photos uses Loki patches and installs next to the original.** Switched 2027-01-02, by the user's decision, from `RookieEnough/De-Vanced` (used since 2026-12-27; before that Akash-Sriram/morphe-google-photos since the 2026-12-04 re-add) to `patches-source = "lokesh-sparrow/loki-patches"` with `version = "auto"` (no force flag). The bundle defaults were left as-is at the switch: on by default are "Unlimited backup (Pixel XL)", "GmsCore support", "Install next to the original", "Only real camera photos count as Camera" (the Loki equivalent of the old DCIM backup control the user wanted on 2027-01-02 — only DCIM/Camera counts as Camera, other folders are picked in Backup > Backup device folders), "Editor tools", "Backup doctor", "Clean shares", "Removable storage" and "Storage audit"; off by default: "AMOLED black (Google Photos)", "Hide AI (Google Photos)", "Hide promos (Google Photos)", "Liquid Glass (Google Photos)" — all four are turned on explicitly via `included-patches` (user decisions 2027-01-02), so all 13 Google Photos patches apply. (`config_update` ignores `included-patches`, so publishing that change needs one Build Modules run with `force_all = true`.) Loki adds its own menu in the app (account avatar > Loki Patches). "Install next to the original" is on by default and installs as `com.google.android.apps.photos.loki` beside the stock Photos (user decision 2027-01-02) — so Obtainium's id changed to match, the old `app.morphe.android.apps.photos` build must be removed by hand, and the phone needs MicroG-RE 8+ signed in to the same Google account. Don't switch to the official package or to `experimental`/force-patched versions without asking. It was dropped on 2026-11-07 for personal reasons — removing it again needs a fresh decision.
10. **Facebook must keep the APKPure source and the superpack desktop unpack.** Added 2026-11-15 by user decision. APKPure only serves the Android 9+ build (`com.facebook.katana` 588.0.0.42.55, minSdk 28), whose DEX files sit in a Superpack store the patcher can't read — so CI decodes the store on the runner itself, with the arm64 library running under unidbg (upstream `-Desktop` mode of `scripts/superpack-unpack.ps1`; needs JDK 21+, which the build job has). Don't change the source, `superpack_unpack()`, or the `superpack-ref` pin without asking. The pin (a main commit) exists only until a HushFacebook release ships the `-Desktop` mode; dropping it then is the planned step, but confirm with the user first. The Android 11+ build (APKMirror, the patches' official target) is behind a Cloudflare challenge and can't be scraped reliably; that stays a manual download the user hasn't wanted. An earlier attempt with an on-device decode + x86_64 emulator failed in CI (KVM) and was reverted 2026-11-12; the `-Desktop` mode is why it works now. On 2027-01-02, by user decision, "Clone install under another package name" and "Disable Play Store updates" (both off by default in the bundle) are turned on via `included-patches` in `[Facebook]`: Facebook now installs beside the stock app as `com.facebook.katana.hush` (the bundle's default clone package name, so Obtainium's id changed to match and the old `com.facebook.katana` build must be removed by hand; push notifications may not reach the clone; its app name is set to just "Facebook" via `patcher-args` instead of the bundle default "Facebook Clone", per user request 2027-01-02), and Google Play no longer offers it updates — that second patch is one-way, as a build without it cannot install over it. Publishing needs one Build Modules run with `force_all = true` (`config_update` ignores `included-patches`), and the first CI build has to prove the clone patch applies on the Android 9+ superpack build. The app version is pinned to 589.0.0.103.55 (2027-01-02, user decision) — `auto` picked 591.1.0.61.56 under HushFacebook v0.30.0, which crashed on open before and after the clone patches; see the Facebook row/history. Don't unpin without the user.

## Signing keys (public, on purpose)

The repo is public, so the signing keys are public too. This matches the upstream project and other forks ([VVispy/morphe-builder](https://github.com/VVispy/morphe-builder) keeps the identical files). The user was told and confirmed: keep this setup, don't change it.

What this means:

- Passwords are hardcoded in `utils.sh` (`123456789`) — that is upstream's design, not a private secret.
- Anyone can sign an APK with the public key. A user installing from this repo trusts the build the same way they trust every upstream j-hc fork: by source, not by signature.
- Patched APKs cannot update over official/Play installs; that's accepted.
- If the user ever wants a new key, users must uninstall and reinstall every built app once. **Ask before** changing anything about signing.
- Signature verification (`sig.txt`) checks **none** of the current apps — all configured apps skip the check (`check_sig` is a no-op for them). Don't assume it protects anything here.

## Repository layout

| Path | Purpose |
|---|---|
| `build.sh` | Entry point: parses config, fetches patch/CLI prebuilts, downloads stock APKs, patches, signs, outputs to `build/` |
| `utils.sh` | All logic: download sources, `get_prebuilts`, `get_patch_last_supported_ver`, APKEditor merge for split bundles, signing, release-changelog assembly |
| `config.toml` | App tables (`[Notesnook]`, `[GooglePhotos]`, `[Truecaller]`, `[Facebook]`); see the app section |
| `sig.txt` | Allowlist of stock-APK signature certs; **none of the current apps are listed**, so the check is a no-op |
| `obtainium-import.json` | Obtainium import file for the public builds — update it when apps/packages/filters change |
| `.github/workflows/ci.yml` | Daily cron 16:00 UTC + manual dispatch; decides whether to build; calls `build.yml` |
| `.github/workflows/build.yml` | Build + release flow — **still named "Build Modules"** (a leftover name; see Known issues) |
| `.gitattributes` | LF enforced for text, binary marking — do not remove or relax |
| `module/` | Magisk module template — **unused** (all apps are `build-mode = "apk"`); leave alone |
| `build-termux.sh` | **Stale upstream script** — it clones upstream, not this repo; don't use (see Known issues) |
| `bin/` | Prebuilt helpers (`apksigner.jar`, `aapt2`, `htmlq`, `tq` TOML parser, `paccer.jar`, `dexlib2.jar`) |

User keeps **`README.md`** short on purpose (rewritten 2026-11-07): apps list with patch-source links + Obtainium instructions. Do not restore the old long upstream README section. Small edits are fine when the apps change; don't rewrite it without asking.

**`CONFIG.md`** is the upstream, generic option reference — it does not match this project anymore (invalid example pins, invites non-arm64 builds, wrong claims about `parallel-jobs`). Treat it as historical reference only. Supported behavior is in `config.toml` comments and this file. Proposing a rewrite or deletion needs the user's approval.

## Current apps

| App | Patch source | Version | Source of stock APK | Notes |
|---|---|---|---|---|
| **Notesnook** | `hxreborn/morphe-patches` (`latest`) | `auto` (highest supported, currently **3.4.17**) | Official GitHub release via `official-dlurl` with `{version}` (same asset the notesnook.com API points to) | hxreborn supports 3.4.12–3.4.17; `patches-version = latest`, so the bundle number moves (v1.97.0 on 2026-12-04). The notesnook.com API only serves `latest` (3.4.18) and cannot serve 3.4.17, so CI downloads 3.4.17. That APK has versionCode 3148851 while the patches target 4197427, so `force-patch = true` adds `-f` — without it Morphe skips both patches ("Applying 0 patches") and CI still goes green. App lock needs a signed-in Notesnook account. |
| **Google Photos** | `lokesh-sparrow/loki-patches` (`latest`) | `auto` (currently **8.4.0.1038368332**) | APKPure via apkeep (`arch=arm64-v8a`) | Switched from De-Vanced on 2027-01-02 by user decision. Loki v3.14.0 supports 8.4.0.1038368332 only (not experimental), so `auto` picks it — APKPure serves it (checked 2027-01-02). Bundle defaults left as-is: "Unlimited backup (Pixel XL)", "GmsCore support", "Install next to the original", "Only real camera photos count as Camera" (DCIM equivalent, on by default), "Editor tools", "Backup doctor", "Clean shares", "Removable storage", "Storage audit" on; "AMOLED black (Google Photos)", "Hide AI (Google Photos)", "Hide promos (Google Photos)" and "Liquid Glass (Google Photos)" are off by default but turned on via `included-patches` (user decisions 2027-01-02, needs a `force_all` run to publish) — so all 13 Google Photos patches apply. Loki adds its own in-app menu (account avatar). "Install next to the original" renames to `com.google.android.apps.photos.loki` beside the stock Photos (user decision 2027-01-02; Obtainium id updated to match, old `app.morphe...` build removed by hand) and needs MicroG-RE 8+. No force flag. First CI build still has to prove it. |
| **Truecaller** | `heval99/Heval-Morphe-Patches` (`latest`) | `auto` (currently **26.43.5**) | APKPure via apkeep | heval v2.2.0: 30 patches, **26.43.5 only**, includes GmsCore support; package stays `com.truecaller`; merged from XAPK. |
| **Facebook** | `SysAdminDoc/HushFacebook` (`latest`) | **589.0.0.103.55** (pinned 2027-01-02; was `auto`) | APKPure via apkeep (Android 9+ build) | The Android 9+ build stores its DEX files in a Superpack archive. CI decodes the store on the runner (`superpack_unpack()` in `utils.sh`, upstream `-Desktop` mode under unidbg) into the Android 11+ layout before patching — needs JDK 21+, no device/emulator. APKPure's Android 9+ build has a different build code than the Android 11+ build the patches target, so `force-patch = true` is set (without it Morphe applies 0 patches). Maintainer confirmed a patched unpack works (Home/Reels), not on a phone. Not in `sig.txt` (signature check skipped). On 2027-01-02 the user turned on "Clone install under another package name" (bundle-default package `com.facebook.katana.hush`, app name overridden to just "Facebook" via `patcher-args` `-OcloneAppName=Facebook` at user request 2027-01-02; Obtainium id updated to match, old build removed by hand, push may not reach the clone) and "Disable Play Store updates" (one-way — a build without it can't install over it) via `included-patches`; needs a `force_all` run to publish, and the first CI build has to prove the clone applies on the Android 9+ build. **Pinned to 589.0.0.103.55 on 2027-01-02 by user decision:** `auto` had picked 591.1.0.61.56 (new in HushFacebook v0.30.0), which crashed on open on the phone both before the clone patches (native crash, x5) and after them (Java VerifyError in class `X.0DR8`), same version code 708120118 — the Android 9+ build the patches force-apply to. 589 is the other version v0.30.0 supports and APKPure serves it (API checked 2027-01-02), but it is unproven on the Android 9+ build; if it crashes too, the fallback is pinning back to the older bundle/588 combo (user's call). |
| **Unified Remote** | `mwbra130/Retro-Bowl-College` (`latest`) | `auto` (currently **3.25.1**) | APKPure via apkeep | Added 2026-12-18 by user decision; the repo name is misleading — the bundle carries patches for ~50 apps, and only "Enable Full" (default on, not experimental) targets Unified Remote: `com.Relmtech.Remote` (exact capital spelling; the lowercase form returns nothing on APKPure), 3.25.1 only, XAPK type (merged before patching like Truecaller). No rename/GmsCore patch, so the package stays as-is. arm64-v8a is not yet proven until the first CI build — `arch = "arm64-v8a"` plus the `arm64_ok` guard fail loudly if wrong. mwbra130 is used by no other app here, so no patch-source owner collision. |

Status as of 2027-01-02 (Google Photos switched to Loki patches); check patches-list.json and the APKPure API when you change anything.

## Building blocks and the state system

- The build only happens when something changed, compared against the `update` branch. `build-state.txt` is the per-app memory (one line per app: source, patch asset, patch fingerprint, configured version); `build.md` is only the migration fallback. The fingerprint is still recorded for history, but **change detection compares the patch asset's release filename** (e.g. `patches-1.19.0.mpp`), not the fingerprint: the builder rewrites bundles with `extensions/shared.*`, so fingerprint comparisons rebuild those apps every day.
- A partial release is **normal**: it contains only the apps that changed. This is why Obtainium needs `fallbackToOlderReleases: true`.
- The daily CI: cron `0 16 * * *` UTC; GitHub delays scheduled runs (seen at ~21:00). Manual dispatch: **CI** workflow. Force a full rebuild: **Build Modules** workflow → run with `force_all = true` (the `CI` workflow has no `force_all` input).
- The `update` branch holds `build.md`, `build-state.txt` and a long-unused `dummy-update.json`. CI owns it; don't hand-edit `build-state.txt`. To force a rebuild deliberately, use `force_all`. To reset history deliberately, delete `build-state.txt` and then manually run the **Build Modules** workflow once (the cron alone will not re-seed it).
- Release notes are generated from the build log; they currently contain stale YouTube/MicroG lines and can show a wrong "Skipped" list (see Known issues).
- Every run that builds also uploads a `build-log-<run>-<attempt>` artifact (14 days, even on failure; skipped when nothing was built) holding `build-log.txt` — the full build-step output, captured with `tee` — plus `build.md`. This applies to manual Build Modules runs and CI-called runs alike (option B, chosen 2026-12-18). Download it from the Artifacts box on the run page for debugging; the whole-job log itself still isn't a file on the runner.
- `.opencode/agents/debugger.md` (added 2026-12-18, mode `all`, read-only) is the log debugger: give it a `build-log-*.zip` (or ask for the latest in Downloads) and it unzips to temp, checks per app whether patches really applied ("Applying N patches", skips, errors), and reports the likely cause and a suggested next step in plain English. It must never edit, commit, or push — fixes stay with the main agent and the user's decision. Its shell commands are allowed without asking (2027-01-02, by user decision — the constant allow-clicks were annoying); the edit tool stays denied.
- `--config-update` in `build.sh` decides what to build. `build.yml` builds and publishes a numbered release (title `Release`).

## Known issues and risks (item 1 is fixed; the rest are not — user decides)

1. **Fixed 2026-12-04: bundles with a shared extension could rebuild every day.** `build-state.txt` stored the fingerprint of the patch file *after* the builder modified it, while the change check compared it against GitHub's original asset fingerprint — bundles with `extensions/shared.*` (MGP) always mismatched. Change detection now compares the release asset's filename instead. Trade-off: if a maintainer silently replaces a file under the same version name, CI won't notice — use `force_all`. Still worth watching after the next CI run.
2. **Silent failures.** If one app fails to build, the others still ship and CI stays green; the release body may still list the failed app. Check the release's assets and the CI log when something looks off, don't trust the release text alone.
3. **`build.yml` is named "Build Modules"** and still carries module logic; all apps are APK-only.
4. **The "Update config" step in `build.yml` has no `GITHUB_TOKEN`**, so patch-source checks use the 60/hour anonymous GitHub API limit; if everything rate-limits, the job fails.
5. **`parallel-jobs` is ignored** — the build always runs serially. `version = "beta"` is documented in CONFIG.md but not implemented.
6. **`config_update` ignores** CLI version changes, included/excluded patches, `patcher-args`, `apkpure-dlurl`, `app-name`, `arch`, `build-mode` — changing only those does not trigger rebuilds; use `force_all`.
7. **Release notes** always contain YouTube/MicroG lines and can contain wrong "Skipped" entries.
8. **`build.sh`** ignores a failing background app less strictly than it should, writes the app name to the release notes *before* patching finishes, and can abort the whole run if a background job errors early in `auto` mode.
9. **`CONFIG.md`** is stale and invites non-arm64 builds; don't point users at it.
10. **`wrapper` mismatch:** `utils.sh` first tries `list-patches --versions --packages -b` — those flags don't exist in Morphe CLI 2.x, so the fallback does the work (harmless, wasteful).
11. **`obtainium-import.json`** is hand-maintained (`exportedAt` is a placeholder, `appVersion` is `0.0.0`); it has no CI validation. Keep the filters in sync with `app-name` and the package IDs.
12. **`sig.txt`** matches nothing — signature checks are effectively disabled for all apps.
13. **Both workflows have `permissions: write-all`** — broader than needed.
14. **Stale leftovers:** `build-termux.sh` (clones upstream), the `module/` folder, the ReVanced-era bug report template, `dummy-update.json` on the `update` branch, `bin/htmlq` and `bin/aapt2` (only used on dead code paths).
15. **Facebook's unidbg decode needs network on every rebuild.** It fetches the Gradle 9.8.2 wrapper distribution (SHA-pinned) and unidbg from Maven Central, on every Facebook build. Upstream's `verification-metadata.xml` doesn't record the junit-bom `.module` files, so `utils.sh` writes `org.gradle.dependency.verification=lenient` into the fetched decoder build — verification failures become warnings, not build failures. If network to Gradle/Maven Central flakes, the Facebook build fails loudly — other apps still ship, as with any app failure.
16. **`config_update` ignores `superpack-unpack` and `superpack-ref`.** Changing only those keys doesn't trigger a rebuild; use `force_all`. Also, the Android 9+ DEX compatibility with HushFacebook's patches is maintainer-confirmed only for Home/Reels — another patch may fail loudly on a rebuild; check the release assets when in doubt.
17. **The `superpack-ref` pin tracks a main commit until a release ships the `-Desktop` mode.** As of 2026-11-15, only the HushFacebook `v0.22.0` release exists (it doesn't contain `-Desktop`); the pin (`2301cfa…`, 2026-11-15) is fetched raw at build time. When a release ships the `-Desktop` mode, drop the `superpack-ref` line — ask the user first.
18. **Facebook permanently excludes "Tab bar at the bottom" (2026-11-15).** That patch refuses to patch on the Android 9+ build (its target code is obfuscated differently from the Android 11+ build); a measurement run showed it's the only failure. It's excluded via `excluded-patches`, so if a NEW patch fails, the Facebook build fails loudly instead of silently shipping more gaps. `config_update` ignores `excluded-patches`, so `force_all` is needed to rebuild.
19. **Morphe can apply 0 patches and still exit successfully.** If the stock APK's versionCode differs from the patch target, the CLI logs "Skipping ... incompatible" and "Applying 0 patches" but CI stays green. Notesnook sets `force-patch = true` to avoid this; when in doubt, check the build log for "Applying N patches". `config_update` ignores `force-patch`, so `force_all` is needed to rebuild.

## Conventions

- **CI is the test suite.** Verify scripts with `bash -n build.sh utils.sh` and leave real verification to GitHub Actions. Don't claim a build works without that check (or a runner log).
- **Config is king.** No per-app hard-coding in scripts. A new app means a `[Table]` in `config.toml`, not a code path.
- **Docs travel with changes.** If behavior changes, update `README.md`, `obtainium-import.json` and this file in the same change. Keep releases and the release note changes in mind.
- **Ask before expanding scope.** Do not fix issues #2–#18 above on your own; list them and let the user choose. (Issue #1 was fixed on 2026-12-04 with the user's approval.)
- **Plain English in everything the user reads.** No jargon without an explanation.
- Commit messages: plain, descriptive.

## Common tasks

### Change an app's version or patches

1. Check the patch bundle's `patches-list.json` for supported versions.
2. Check the download source actually serves the version (for APKPure: the free API, see below).
3. Update `config.toml`; update `README.md` / `obtainium-import.json` / this file if anything user-visible changes.
4. Verify with `bash -n build.sh utils.sh`. Push it (see hard constraint 6) and let CI verify the real build.

`config_update` ignores `official-dlurl` (like the keys in issue #6), so changing only that link needs one **Build Modules** run with `force_all = true` to publish the new version.

APKPure coverage check (the same endpoint apkeep uses):

```
GET https://api.pureapk.com/m/v3/cms/app_version?hl=en-US&package_name=<pkg>
Headers: x-cv: 3172501, x-sv: 29
```

Grep versions with `([a-zA-Z0-9.\-]+):\([0-9a-fA-F]{40,}` (binary protobuf). Caution: newer builds listed on the site are Premium-gated and not served by the free API, and the ChromeOS pseudo-entry (`2000000000.0.0-CrOS`) must be ignored.

### Adding an app

**Only if the user decides to add one.** Checklist:

1. Confirm the patch bundle's `patches-list.json` supports the app and which versions.
2. Confirm the download source (APKPure or official) actually serves a supported arm64-v8a build.
3. Add `[Some-App]` to `config.toml` with `patches-source`, `arch = "arm64-v8a"`, `build-mode = "apk"`; `version = "auto"` unless the patches target a single version, then pin and document why.
4. Watch for a patch-source owner collision: two apps from the same GitHub owner can reuse the first app's cached bundle (`temp/<owner>-rv`).
5. Add a matching entry to `obtainium-import.json` (`apkFilterRegEx` substring of the output filename) and add the app to `README.md` (bold name + link to patch source).
6. Update this file and `CONFIG.md` notes if they reference the app set.

### Troubleshooting a failed build

Read the failing step's log before changing anything:

- "could not get prebuilts" → patch/CLI fetch or picker issue.
- "Could not download" → source/network; for APKPure apps, check the free API coverage.
- `get_patch_last_supported_ver failed` or empty output → CLI output changed or the patch list is unsupported — pin `version` temporarily and tell the user.
- Install/patch step failures → usually a version pin mismatch.
- "superpack-unpack failed" → the desktop decode failed (look for lines starting MISMATCH/UNLISTED/MISSING/REFUSED, meaning the store didn't match the APK, or a network error fetching Gradle/unidbg). The unpacker output goes to the job log; the other apps still build and the release still publishes.
- If one app failed but others succeeded, the release still publishes — inspect assets and the build log.

### Forcing or resetting a rebuild

- **Force a full rebuild:** run the **Build Modules** workflow with `force_all = true`.
- **Reset the state file:** delete `build-state.txt` on the `update` branch deliberately, then run **Build Modules** once — it will re-seed the file. Never edit it by hand.
- The `CI` workflow (cron/manual) has no `force_all` input; don't add one or rewire triggers without the user asking.
- Changing only `official-dlurl` (e.g. Notesnook's `{version}` link) also needs `force_all` once; `config_update` does not watch download URLs.

## User preferences and history

- **Google Photos Liquid Glass on (2027-01-02):** the user asked to enable "Liquid Glass (Google Photos)" too (off by default in Loki v3.14.0), added to `included-patches` in `[GooglePhotos]` — so all 13 Google Photos patches now apply; only the two generic bundle-wide patches ("Change package name", "Remove ads and trackers") still log as "Skipping disabled", which is expected. Published only after a `force_all` run, since `config_update` ignores that key.
- **Google Photos extra patches on (2027-01-02):** the user asked to enable "AMOLED black (Google Photos)", "Hide AI (Google Photos)" and "Hide promos (Google Photos)" — all off by default in Loki v3.14.0 — via `included-patches` in `[GooglePhotos]`. Published only after a `force_all` run, since `config_update` ignores that key.
- **Google Photos patch switch to Loki (2027-01-02):** the user asked to migrate Google Photos patches to [lokesh-sparrow/loki-patches](https://github.com/lokesh-sparrow/loki-patches) (v3.14.0 at the switch; supports Photos 8.4.0.1038368332 only, not experimental — APKPure serves it, checked via its API). Kept `version = "auto"` (no force flag) and APKPure. Bundle defaults left as-is, so no `included-patches` any more: the De-Vanced "Enable DCIM folders backup control" entry was removed because that patch name does not exist in Loki; its equivalent "Only real camera photos count as Camera" is on by default. The user chose Loki's default "Install next to the original", so the app now installs as `com.google.android.apps.photos.loki` beside the stock Photos instead of `app.morphe.android.apps.photos` — Obtainium's id was updated to match, the old build must be removed by hand, and MicroG-RE 8+ is needed. First CI build still has to prove it.
- **Google Photos DCIM on (2027-01-02):** run 58's log showed "Skipping disabled: Enable DCIM folders backup control (default)", so the patch never applied; the user reported DCIM control and Spoof features (uploads counting toward storage) not working, and no Morphe settings option. De-Vanced's Spoof features has no settings page — it is fixed to Pixel XL (`marlin`) via its build-info dependency, and it did apply in run 58; uploads counting toward storage is a known upstream limitation (open De-Vanced issue #77: storage-quota check hits even after model spoof on some devices), not a missing patch in our build. The user chose to turn DCIM on via `included-patches`; published only after a `force_all` run, since `config_update` ignores that key.
- **Google Photos patch switch (2026-12-27):** the user asked to use [RookieEnough/De-Vanced](https://github.com/RookieEnough/De-Vanced) patches instead of MGP. Kept `version = "auto"` (no force flag) and APKPure; `auto` now picks 8.2.1.1030128190. Bundle defaults left as-is (DCIM backup control stays off). The installed name stays `app.morphe.android.apps.photos`, so Obtainium needs no change. First CI build still has to prove it.
- The user had Google Photos removed on 2026-11-07 for personal reasons (other apps cover it; releases stayed 3 apps), then **re-added it on 2026-12-04** with MGP patches. They chose `version = "auto"` (8.0.0.1011730683) over the experimental 8.3.0, and chose to compare patch release filenames instead of fingerprints to stop daily rebuilds.
- **Unified Remote (2026-12-18):** the user asked to add it with mwbra130 patches (repo named Retro-Bowl-College, but it carries ~50 apps' patches; v0.0.4 at addition) and chose `version = "auto"` over pinning 3.25.1. APKPure download, exact package id `com.Relmtech.Remote`. First CI build still has to prove the arm64-v8a part exists.
- **Notesnook (2026-12-04):** the user chose to download the patch-compatible stock APK from the official GitHub release via `official-dlurl = ".../{version}-android/notesnook-arm64-v8a.apk"` with `version = "auto"`, because the notesnook.com API only serves latest/beta. The user then chose `force-patch = true` after the CI log showed "Applying 0 patches": that GitHub APK has versionCode 3148851 while the patches target 4197427, so Morphe skipped both patches.
- **Facebook pinned to 589.0.0.103.55 (2027-01-02):** the 591.1.0.61.56 build that `auto` picked under HushFacebook v0.30.0 crashed on open on the phone — native crash x5 before the clone patches (crash logs 07:34–07:43, package `com.facebook.katana`) and Java VerifyError (`X.0DR8.A0A`, Boolean vs Undefined) after them (11:20, `com.facebook.katana.hush`), same version code 708120118 both times, so the clone change was not the cause. The user chose to pin the app version to 589.0.0.103.55 (the other supported version; APKPure API lists it) instead of `auto`; patches stay `latest` and the clone patches stay on. 589 on the Android 9+ build is unproven — if it crashes too, fall back to the older bundle/588 combo only with the user's say-so.
- **Facebook clone install + no Play Store updates on (2027-01-02):** the user asked to enable "Clone install under another package name" and "Disable Play Store updates" (both off by default in HushFacebook) via `included-patches` in `[Facebook]`, after being told the clone installs as `com.facebook.katana.hush` beside the stock app (Obtainium id updated, old build removed by hand, push may not reach the clone) and that disabling Play Store updates is one-way. Published only after a `force_all` run, since `config_update` ignores that key; first CI build still has to prove the clone patch applies on the Android 9+ superpack build.
- **Facebook was re-added on 2026-11-15 by user decision** (it had been dropped, then re-added 2026-11-12 and reverted after a KVM/emulator failure on GitHub Actions). The unlock was HushFacebook's `-Desktop` superpack unpacker: the store decodes on the runner itself under unidbg, no device or emulator. The user wants it for the user's uncle. The maintainer confirmed a patched unpack works (Home/Reels); the Android 9/10 phone case is untested.
- The user wants every app kept up to date as far as sources allow. **If a pin can be relaxed, tell the user — they will decide.**
- The user's mom uses Truecaller; it should keep working.
- Keep upstream sync **once in a while**, deliberately — agents propose, the user merges.
- Upstream **HushFacebook and lokesh-sparrow/loki-patches are not the user's project** — treat them as third-party sources.
- User notifications: GitHub emails are enough; no other channel needed.
- Repo created 2026-11-04; releases 1–9 as of 2026-11-07, all 9 CI runs green; Facebook re-added 2026-11-15; Google Photos re-added 2026-12-04; sole maintainer **n3thshan**; issues enabled but none open.

## When unsure

Ask the user. Don't guess at version pins, source URLs, signing changes, triggers, or rewires. Small, reviewed steps beat clever automation here.
