# DSH 0.3 compatibility fork

Unofficial fork of [ranxianglei/billion-context](https://github.com/ranxianglei/billion-context), maintained by [@Jiang-star-qing](https://github.com/Jiang-star-qing). The upstream project and its MIT license are unchanged; original copyright remains with ranxianglei. Not affiliated with or endorsed by the upstream author.

## What branch `dsh-030-fit` contains

Base: upstream `master` at `22d027dd6` (2026-12-16), plus these commits on top:

- Upstream PR #8730 commits (`6aa0f9121`, `4633b19a1`, `ef85b86bc`): register tools on the root context so DSH 0.3 PTC sessions can see them, plus registration-lifetime hardening.
- Upstream PR #8593 commit (`801d23b32`): keep `INVALID_TOOL_ARGUMENTS` in the retry whitelist.
- Upstream PR #8701 commit (`dace03621`): raise the tested-build cap and e2e anchor to DSH 0.3.0-rc.2.
- Fork-only commit (`2ce590885`):
  - `src/agent/dsh-native.ts` — declare optional `auth` on web routes. `/bili/origin` is `anonymous` (the settings client polls this probe from the DSH web origin; DSH 0.3 otherwise defaults routes to `required`). `/__bili` stays `required` because its handler forwards to the loopback admin proxy and does not check caller Origin/loopback itself. Addresses the remaining route-auth item of #8639.
  - `package.json` — add `engines.dsh: ">=0.2.0-rc.2 <0.4.0-0"`. DSH 0.3's plugin compatibility check reads `engines.dsh` when present.
  - `src/server/protocol-guard.ts` — allowlist exactly `x-deepseek-harness-user-id`, `x-deepseek-harness-session-id`, `x-deepseek-harness-compact`. DSH 0.3's DeepSeek adapter stamps these on model requests; without the allowlist, egress-on plugin-lane requests fail with HTTP 400 `Non-protocol header(s) rejected: ...`.
  - `tests/protocol-guard.test.ts` — regression tests for the allowlist.
- Docs only (this file and the README notice).

Not included: upstream PR #7117 and #7179 (agent-preset compaction coverage), and anything not listed above. Other #8639 items are covered by the upstream PRs included in this branch.

## Tested on

DSH 0.3.0-rc.2, Windows 11 x64 (2026-12-16):

- Headless profile: after `dsh plugin --profile <name> add file:<tgz>`, `acp_status` reported ACTIVE SURFACE (`pack=default`, host `billion-context 0.1.219`), and the compression tools `compress` / `decompress` / `search_context` / `acp_status` / `acp_cache` / `acp_read_original_image` were available.
- Web profile in an isolated `DSH_HOME`: server started; `GET /bili/origin` returned 200 `{"origin":"http://127.0.0.1:18787","contextTab":true}`; `/__bili` returned 401; `/` returned 401.
- Desktop (Electron) profile on Windows: `/bili/origin` returned 200 and `/__bili` returned 401 after enabling. The CLI refuses `dsh plugin --profile desktop ...` (desktop profile is managed exclusively by the app), so enable it by editing `package.json` and running pnpm, as described below.
- Build: `npm ci`, kernel and pi-subagents builds, `npm run build`, `npm pack` succeeded; `node --import tsx --test tests/protocol-guard.test.ts` 20/20 pass; typecheck passes. Full suite on Windows: 114 pass, 1 fail from a pre-existing temp-directory EPERM cleanup in `tests/tmp-rm.ts` (not an assertion failure).

This fork has only been tested against DSH 0.3.0-rc.2 on Windows. Other DSH 0.3 releases, platforms, and providers are untested. The branch may be rebased onto newer upstream `master` commits.

## Build and install

```bash
npm ci
npm --prefix kernel ci && npm --prefix kernel run build
npm --prefix pi-subagents ci && npm --prefix pi-subagents run build
npm run build
npm pack   # -> billion-context-0.1.219.tgz
```

For a CLI-managed profile (`headless`, `web`, `tui`, ...):

```bash
dsh plugin --profile <name> add file:<path-to-tgz>
```

For the desktop profile:

1. Back up `%USERPROFILE%\.dsh\profiles\desktop\package.json`, `cordis.patch.yml`, `cordis.yml`, `pnpm-lock.yaml`, `pnpm-workspace.yaml`.
2. Edit `package.json`: point the `billion-context` dependency at `file:<path-to-tgz>` and append `"billion-context"` to `dsh.profile.bundles`. Save as UTF-8 **without BOM** (PowerShell 5.1's `Set-Content -Encoding UTF8` adds a BOM, which JSON.parse rejects).
3. In the profile directory, install with DSH's bundled runtime:
   `...\resources\runtime\primary-runtime\dependencies\node\bin\node.exe ...\resources\runtime\primary-runtime\dependencies\pnpm\bin\pnpm.mjs install --no-frozen-lockfile`
4. Restart the app.

## Rollback

Restore the backed-up profile files (or remove `billion-context` from `dsh.profile.bundles` and the dependency), run pnpm install again, and restart DSH.
