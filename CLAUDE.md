# CLAUDE.md

Guidance for Claude Code in `eumarcodev/Helios-Server`, the game-stream host (Windows). Its Android client is Selene (`../Selene-Game-Streaming`).
Workspace-wide rules (language, bench, issue tracking) live in `../CLAUDE.md`. This file keeps only hard rules and critical commands.

## 1. Critical commands

All C++ builds run inside MSYS2 UCRT64 (GCC, Ninja). From PowerShell/Bash prefix commands with
`C:\msys64\msys2_shell.cmd -defterm -here -no-start -ucrt64 -c "<cmd>"` and set `PROCESSOR_ARCHITECTURE=AMD64` (otherwise the prebuilt FFmpeg path breaks).

```bash
cmake -B build -G Ninja -S . -DBUILD_TESTS=ON
ninja -C build
(cd build/tests && ./test_helios)                              # full suite, required before every PR: 0 failures
(cd build/tests && ./test_helios --gtest_filter=Suite.Name)    # single test
# web UI, inside src_assets/common/assets/web-react: npm ci, then npm run lint / typecheck / test:unit / e2e / build
cpack -G NSIS --config build/CPackConfig.cmake                 # installer Helios.exe; -G ZIP for portable
```

- The `web-ui` target needs the Windows `node.exe` (not the MSYS2 package) on `PATH`.
- Before trusting a PyroWave test, check the host log for `PyroWave: packet size`: without it the stream is HEVC.
- `gh` is at `C:\Program Files\GitHub CLI\gh.exe` and is not on `PATH`.

## 2. Hard rules

- **IMPORTANT: `config::helios` is initialised positionally**: a new field goes in the same order in `config.h` and `config.cpp`. A new option is complete only with
  `config::parse`, the web UI (`features/config/domain/config-tabs.ts` + UI), locale keys in both `en.json` and `pt_BR.json`, and `docs/configuration.md` (`test_config_consistency`).
- **IMPORTANT: the version file is `version.txt`, NEVER `VERSION`** (it shadows the C++ `<version>` header on Windows).
- **Do NOT reintroduce the FFmpeg flush for `*_amf` codecs** in `~avcodec_encode_session_t` (`src/video.cpp`): AMD AMF hangs at session teardown.
- Keep `BOOST_VERSION` in `cmake/dependencies/Boost_Helios.cmake` equal to the MSYS2 Boost package (`find_package(... EXACT)`).
- Branches: `feature/*` from `develop` (the default branch), PR to `develop`. **No `release/*`, `hotfix/*` or nightly.** Never commit directly to `develop`
  or `master`: the `master-develop` ruleset rejects direct pushes, force-pushes and deletion of both.
- Commits and PRs are authored as `eumarcodev`; Conventional Commits, one commit per logical phase, no temporary debug code. C/C++ style: `.clang-format`.
- Pull requests are not built in CI: run the local build and the full `test_helios` before opening one. PRs follow `.github/PULL_REQUEST_TEMPLATE.md`
  and say honestly what was not tested; performance PRs carry measured before/after numbers. Never use closing keywords (`Fixes #N`).
- Use only the Helios name ("Helios extensions" for protocol additions); upstream names only in the README credits. The serverinfo states
  `SUNSHINE_SERVER_FREE`/`SUNSHINE_SERVER_BUSY` (`src/nvhttp.cpp`) keep that spelling on purpose: clients parse them.
- Change only what the task needs; unrelated findings become a new issue in this repo (English, labels).
- Each merge to `develop` publishes an RC; stable only through the `develop` → `master` PR. After a stable, merge the `chore: start X.Y.0` PR before the next
  merge into `develop`. Follow every run to the end before calling the work done (`.github/RELEASING.md`).
- `helios.log` is recreated on every service restart: delete it or check timestamps before reading it.

## 3. Out of scope

Do not change without being asked:
- **The `HELIOS_UPDATE_REPO` CMake option** and the `HELIOS_*`-only environment of app commands.
- **README credits and lineage section**, and the legacy migration (`config::migrate_legacy_file`/`migrate_legacy_options`, `remove-legacy-binaries.bat`).
- **`third-party/` submodules**: never edit in place; change the fork by PR, then bump here.
- **Release workflows and `master`**: do not release, promote or edit `.github/workflows` unless asked.
- **The user's uncommitted drafts** (e.g. `branding/logo-drafts/`) and `test_helios` outputs (`test_helios.log`, `write_file_test_*.txt`): never commit them.
- **The installed Helios** in `C:\Program Files\Helios` and `HeliosService`: needs elevation; restore the official exe/DLL/config after any test.

## 4. More context: ai-memory

Architecture map, build environment details and history live in ai-memory (workspace `game-streaming`, project `helios-server`):
`concepts/helios-repo-guide`, `gotchas/` (amf-encoder-flush-hang, boost-version-pin, pyrowave-build-rebuild-and-link-pitfalls, react-web-ui),
`procedures/legacy-install-upgrade-check`, `procedures/react-web-ui-validation`; release flow in `network-game:procedures/dev-release-workflow`.
