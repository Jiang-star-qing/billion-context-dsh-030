# DSH 0.3 compatibility fork

Unofficial fork of [ranxianglei/billion-context](https://github.com/ranxianglei/billion-context), maintained by [@Jiang-star-qing](https://github.com/Jiang-star-qing). The upstream project and its MIT license are unchanged; original copyright remains with ranxianglei. Not affiliated with or endorsed by the upstream author.

> **Install for DSH 0.3 (recommended):** use the tarball from this fork's GitHub Release — [v0.1.221-dsh.1](https://github.com/Jiang-star-qing/billion-context-dsh-030/releases/tag/v0.1.221-dsh.1), asset [billion-context-0.1.221.tgz](https://github.com/Jiang-star-qing/billion-context-dsh-030/releases/download/v0.1.221-dsh.1/billion-context-0.1.221.tgz) (SHA-256 `36f51cb9966bc19865f3c0d879ec4128c0d19eae0dcd269a2391ef1675324f55`). The fix is **not** in the upstream npm package (`billion-context@0.1.219`), so installing by plain package name pulls a build without it.

## What branch `dsh-030-fit` contains

Base: upstream `master` during 2026-12-16 (commit `22d027dd6` is an ancestor; later upstream merges such as #8779 are included), plus these fork commits:

- Upstream PR #8730 commits (`6aa0f9121`, `4633b19a1`, `ef85b86bc`): register tools on the root context so DSH 0.3 PTC sessions can see them, plus registration-lifetime hardening.
- Upstream PR #8593 commit (`801d23b32`): keep `INVALID_TOOL_ARGUMENTS` in the retry whitelist.
- Upstream PR #8701 commit (`dace03621`): raise the tested-build cap and e2e anchor to DSH 0.3.0-rc.2.
- `630cad043` `fix(protocol-guard): allow DSH 0.3 DeepSeek adapter attribution headers` — allowlist exactly `x-deepseek-harness-user-id`, `x-deepseek-harness-session-id`, `x-deepseek-harness-compact`. DSH 0.3's DeepSeek adapter stamps these on model requests (the user id is the per-installation anonymous id and cannot be stripped by the client); without the allowlist, egress-on plugin-lane requests fail with HTTP 400 `Non-protocol header(s) rejected: ...`. No prefix tolerance: other `x-deepseek-harness-*` headers stay rejected.
- `a7fdaf152` `fix(protocol-guard): allow DSH 0.3 DeepSeek account-token auth headers` — allowlist `x-dsh-auth-token`, `x-client-platform`, `x-client-version` (sent with DSH's account inference credential).
- `630cad043` and `a7fdaf152` also add regression tests in `tests/protocol-guard.test.ts`.
- Route-auth and `engines.dsh` work from the fork-only commit remains in the branch: `src/agent/dsh-native.ts` declares optional `auth` on web routes — `/bili/origin` is `anonymous` (the settings client polls this probe from the DSH web origin; DSH 0.3 otherwise defaults routes to `required`), while `/__bili` stays `required` because its handler forwards to the loopback admin proxy and does not check caller Origin/loopback itself (addresses the remaining route-auth item of #8639). `package.json` adds `engines.dsh: ">=0.2.0-rc.2 <0.4.0-0"`.
- `b455774fa` docs only (this file and the README notices); `9ec19c924` chore: sync package-lock with `0.1.221` and `engines.dsh`.

Not included: upstream PR #7117 and #7179 (agent-preset compaction coverage), and anything not listed above. Other #8639 items are covered by the upstream PRs included in this branch.

Upstream submission: PR [ranxianglei/billion-context#8768](https://github.com/ranxianglei/billion-context/pull/8768), rebased onto master `99add29e2c` on 2026-12-26 with CI green. Until it is merged and published to npm, install this fork's Release.

## Tested on

DSH 0.3.0-rc.2, Windows 11 x64 (2026-12-16) — runtime smoke with the 0.1.219 build of this fix set:

- Headless profile: after `dsh plugin --profile <name> add file:<tgz>`, `acp_status` reported ACTIVE SURFACE (`pack=default`, host `billion-context 0.1.219`), and the compression tools `compress` / `decompress` / `search_context` / `acp_status` / `acp_cache` / `acp_read_original_image` were available.
- Web profile in an isolated `DSH_HOME`: server started; `GET /bili/origin` returned 200 `{"origin":"http://127.0.0.1:18787","contextTab":true}`; `/__bili` returned 401; `/` returned 401.
- Desktop (Electron) profile on Windows: `/bili/origin` returned 200 and `/__bili` returned 401 after enabling. The CLI refuses `dsh plugin --profile desktop ...` (desktop profile is managed exclusively by the app), so enable it by editing `package.json` and running pnpm as described below.
- Build: `npm ci`, kernel and pi-subagents builds, `npm run build`, `npm pack` succeeded; `node --import tsx --test tests/protocol-guard.test.ts` 20/20 pass; typecheck passes. Full suite on Windows: 114 pass, 1 fail from a pre-existing temp-directory EPERM cleanup in `tests/tmp-rm.ts` (not an assertion failure).

Build 0.1.221, Windows 11 x64, Node v24.20.0 / npm 11.19.0 (2026-12-26):

- `npm run build` succeeded; `dist/build-info.json` records `commit=9ec19c92`, ref `dsh-030-fit`; `npm pack` produced `billion-context-0.1.221.tgz` (78 files, 3,287,639 bytes, SHA-256 `36f51cb9966bc19865f3c0d879ec4128c0d19eae0dcd269a2391ef1675324f55`), uploaded as the Release asset.
- Upstream PR #8768 CI on the rebased branch: all checks green (28 success, 24 skipped).

Limitations: runtime smoke was on DSH 0.3.0-rc.2 on Windows. DSH 0.3.0-rc.3's plugin manager documents the same **Add plugin** inputs (package name with optional version, Git address, tarball link, or local path), but the full runtime smoke was not repeated on rc.3 in this round. Other platforms and providers are untested. The branch may be rebased onto newer upstream `master` commits.

## Install from the Release (recommended)

Release: [v0.1.221-dsh.1](https://github.com/Jiang-star-qing/billion-context-dsh-030/releases/tag/v0.1.221-dsh.1) — asset `billion-context-0.1.221.tgz`.

- **DSH desktop app (0.3.x)**: open **Plugins → Add plugin**, paste the asset URL
  `https://github.com/Jiang-star-qing/billion-context-dsh-030/releases/download/v0.1.221-dsh.1/billion-context-0.1.221.tgz`
  or pick the downloaded `.tgz` as the local path, confirm, click **Enable now** if offered, and restart.
- **CLI-managed profile** (`headless`, `web`, `tui`, ...): download the asset, then `dsh plugin --profile <name> add file:<path-to-tgz>` and restart the profile.
- The `.tgz` is self-contained (`dist/` included). Do **not** install by the bare npm name `billion-context` for DSH 0.3 (upstream npm is 0.1.219 without these fixes), and do not install a plain git checkout through Add plugin (source only, no `dist/`).
- If GitHub Releases is slow or blocked, download the same asset through a GitHub mirror and use the local-file path.

Note on self-updates: billion-context has its own updater that follows the npm registry (`autoUpdate`, default on; env `ACP_AUTO_UPDATE=0` or config `autoUpdate: false` disables it). npm currently serves 0.1.219, older than 0.1.221, so nothing overwrites this install today. If upstream later publishes a version newer than 0.1.221, the updater may replace the profile copy with the upstream build (which may or may not include this fix); disable auto-update if you want to stay on this fork.

## Build and install from source

```bash
npm ci
npm --prefix kernel ci && npm --prefix kernel run build
npm --prefix pi-subagents ci && npm --prefix pi-subagents run build
npm run build
npm pack   # -> billion-context-0.1.221.tgz
```

For a CLI-managed profile (`headless`, `web`, `tui`, ...):

```bash
dsh plugin --profile <name> add file:<path-to-tgz>
```

Manual desktop-profile route (alternative to **Add plugin**; use it if the app route is unavailable):

1. Back up `%USERPROFILE%\.dsh\profiles\desktop\package.json`, `cordis.patch.yml`, `cordis.yml`, `pnpm-lock.yaml`, `pnpm-workspace.yaml`.
2. Edit `package.json`: point the `billion-context` dependency at `file:<path-to-tgz>` and append `"billion-context"` to `dsh.profile.bundles`. Save as UTF-8 **without BOM** (PowerShell 5.1's `Set-Content -Encoding UTF8` adds a BOM, which JSON.parse rejects).
3. In the profile directory, install with DSH's bundled runtime:
   `...\resources\runtime\primary-runtime\dependencies\node\bin\node.exe ...\resources\runtime\primary-runtime\dependencies\pnpm\bin\pnpm.mjs install --no-frozen-lockfile`
4. Restart the app.

## Rollback

Restore the backed-up profile files (or remove `billion-context` from `dsh.profile.bundles` and the dependency), run pnpm install again, and restart DSH.
