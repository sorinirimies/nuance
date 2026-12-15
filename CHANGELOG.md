# Changelog

All notable changes to this project are documented here. It is generated from
[Conventional Commits](https://www.conventionalcommits.org) by
[git-cliff](https://git-cliff.org) — do not edit it by hand.

## [0.11.4](https://github.com/sorinirimies/nuance/compare/v0.11.3...v0.11.4) — 2026-12-15

### 📦 Dependencies

- Nightly cargo update 2026-12-14 ([`d92b30c`](https://github.com/sorinirimies/nuance/commit/d92b30cc36fc4616bc7575b4849de86de7478828))
- Nightly cargo update 2026-12-11 ([`1fd0402`](https://github.com/sorinirimies/nuance/commit/1fd04026b138c4f02c0e4fc135ee2282b50e94e3))
- Nightly cargo update 2026-12-10 ([`8ce5681`](https://github.com/sorinirimies/nuance/commit/8ce56817196bcc05dfaad85b89f2e95be23d13b3))
- Nightly cargo update 2026-12-09 ([`83e0201`](https://github.com/sorinirimies/nuance/commit/83e0201c9983617a5fa7854a72363b2c6b0c5369))
- Nightly cargo update 2026-12-05 ([`c2d087f`](https://github.com/sorinirimies/nuance/commit/c2d087ffb032b0be52503d2e4baaee8db7fd50f5))
- Nightly cargo update 2026-12-04 ([`3ec1f82`](https://github.com/sorinirimies/nuance/commit/3ec1f823092f2836f80ef8c012e3e79c1dd1b9ae))
- Nightly cargo update 2026-12-02 ([`6f741bf`](https://github.com/sorinirimies/nuance/commit/6f741bf71596e0f6baf9d64511edbbe42455f402))
- Nightly cargo update 2026-12-01 ([`f3bbfdc`](https://github.com/sorinirimies/nuance/commit/f3bbfdc443c988be4cc9d95c96276e6b8320d1e3))
- Nightly cargo update 2026-11-27 ([`67aad3f`](https://github.com/sorinirimies/nuance/commit/67aad3f124b2194ae488452984e12a97c6817ac2))
- Nightly cargo update 2026-11-26 ([`d51626e`](https://github.com/sorinirimies/nuance/commit/d51626e0d0182ac21d48ecf2e2cc30aa7a7bb0aa))
- Nightly cargo update 2026-11-24 ([`f0639ee`](https://github.com/sorinirimies/nuance/commit/f0639eee38c56380ccb758a3a8dc7ba3d8af72ef))
- Nightly cargo update 2026-11-18 ([`2fd0db8`](https://github.com/sorinirimies/nuance/commit/2fd0db82a8526202d1c7c1ee2c8b3d3749eb7235))
- Nightly cargo update 2026-11-17 ([`ed6bda6`](https://github.com/sorinirimies/nuance/commit/ed6bda63cfa15001eb4039cadef4bed4bb38bd49))
- Nightly cargo update 2026-11-14 ([`76356ce`](https://github.com/sorinirimies/nuance/commit/76356ce89fa21d1614b639f0195f5d90d3cd6172))
- Nightly cargo update 2026-11-13 ([`74aaf5b`](https://github.com/sorinirimies/nuance/commit/74aaf5b850fd56ba33e87d4b190a43374f0d87b8))
- Nightly cargo update 2026-11-12 ([`87e9c6d`](https://github.com/sorinirimies/nuance/commit/87e9c6d15238660e0c779b62e751c195692aca74))
- Nightly cargo update 2026-11-11 ([`93be212`](https://github.com/sorinirimies/nuance/commit/93be2126827b8e58a00a4c4657dc674be298c7c4))
- Nightly cargo update 2026-11-10 ([`3042cf2`](https://github.com/sorinirimies/nuance/commit/3042cf2fcdbac91995b77ba8479f5b5a5abbc29b))
- Nightly cargo update 2026-11-09 ([`543956f`](https://github.com/sorinirimies/nuance/commit/543956f159ddc788f2f1dfcd3df4efd994217331))

### 🔄 CI and release

- Bump softprops/action-gh-release from 2 to 3 (#4) ([`f625d1b`](https://github.com/sorinirimies/nuance/commit/f625d1b35b97dfa55ae9862dad47a9764def74a3))
- Fix workflow parity tests for the Codeberg mirror; deps: serde_json 1.0.157 ([`d2a6245`](https://github.com/sorinirimies/nuance/commit/d2a6245c7437cd5c24c2dc8d808e75a4a5f3e011))
- Skip the Git LFS pre-push check when mirroring to Codeberg ([`f4b3931`](https://github.com/sorinirimies/nuance/commit/f4b393170960c906b8c44155df799629ca4b7906))
- Mirror the default branch and tags to Codeberg ([`46121ee`](https://github.com/sorinirimies/nuance/commit/46121ee46eaf47eaf646cc21040afd9cd3ff76e5))
- Move the nightly failure notice into scripts/ci/notify_failure.nu ([`d566aff`](https://github.com/sorinirimies/nuance/commit/d566aff583e3cfefccba84718e4bff6e69084cb6))
- Open an issue when the nightly fails; fix header comment ([`8bcd91b`](https://github.com/sorinirimies/nuance/commit/8bcd91b3550ed8cb1bb5be1ca1cf1846a9f9adf1))

## [0.11.3](https://github.com/sorinirimies/nuance/compare/v0.11.2...v0.11.3) — 2026-11-09

### 🐛 Bug fixes

- **windows:** Truecolor in PowerShell consoles and no Nerd Font glyphs by default ([`611f76a`](https://github.com/sorinirimies/nuance/commit/611f76a30d2d43618ee1d1994f84bfbbd5350c17))

### 🧪 Tests

- Pin Nerd Font glyphs in the user-style render check (off by default on Windows) ([`3cea8bb`](https://github.com/sorinirimies/nuance/commit/3cea8bb89b723114f9d4a7425a33e0466d6220cf))

## [0.11.1](https://github.com/sorinirimies/nuance/compare/v0.11.0...v0.11.1) — 2026-11-08

### 📦 Build

- **release:** .deb/.rpm packages, Homebrew tap, Scoop bucket and AUR nuance-bin ([`84d7291`](https://github.com/sorinirimies/nuance/commit/84d729196992ab9cec0ced4ec0f6e6b3dd2a0853))

## [0.11.0](https://github.com/sorinirimies/nuance/compare/v0.10.0...v0.11.0) — 2026-11-08

### ✨ Features

- **release:** Ship a Windows binary; run the CLI integration tests on Windows ([`135cd8e`](https://github.com/sorinirimies/nuance/commit/135cd8ef6ce226d7e68dd4b06e20be43ada9a6f0))

## [0.10.0](https://github.com/sorinirimies/nuance/compare/v0.9.1...v0.10.0) — 2026-11-08

### ✨ Features

- Cross-platform follow-ups (Windows battery + VT, macOS Ghostty dir, nu installers, cached autoload dir, purge from script state list, doctor drift hint, Gitea cross-check) ([`93e9b61`](https://github.com/sorinirimies/nuance/commit/93e9b61e0db62831d426b3beec363517fb05dae1))
- **cli:** --version; the CLI tests and release are Unix-only ([`0e383fe`](https://github.com/sorinirimies/nuance/commit/0e383feda6bc8f7e004a6a462a3fc14592962e85))
- **tui:** Theme picker chrome with tui-nuances (NUANCE_UI_THEME, ^T/^Y) ([`827e0b4`](https://github.com/sorinirimies/nuance/commit/827e0b4429b40a429254ab39ca4e57775e864a72))

### 🐛 Bug fixes

- Cross-platform hardening (raw-string source, vendored refresh, terminal restore, OS appearance on macOS light/Windows/KDE) ([`1fe05dd`](https://github.com/sorinirimies/nuance/commit/1fe05dd3eb88e772025ba5025ac35e3f4bc8e8f7))
- **nu:** Backtick-quote sourced path (Windows spaces/backslashes); test on all OSes ([`6e681c1`](https://github.com/sorinirimies/nuance/commit/6e681c17659f2e365b56510838a1754437d31426))

### ♻️ Refactor

- Remove dead_code allows the build doesn't need; gate on unused dependencies ([`8052cb4`](https://github.com/sorinirimies/nuance/commit/8052cb4bbc6be8dd73e4b2ab25ebe2c033375377))
- Drop unused fuzz dependencies and unneeded pub; gate on unused dependencies ([`6982aef`](https://github.com/sorinirimies/nuance/commit/6982aefb4a6e7514525c2d4c2558a61878b01aa2))

### 📚 Documentation

- Restore the Fuzz badge ([`fc68c05`](https://github.com/sorinirimies/nuance/commit/fc68c05666b53c99d5359b8f70b9afe90523416c))

### 📦 Dependencies

- Nightly cargo update 2026-11-07 ([`5410f7b`](https://github.com/sorinirimies/nuance/commit/5410f7b9321a28a292462ba76de7e91588f3b064))
- Nightly cargo update 2026-11-06 ([`692e07d`](https://github.com/sorinirimies/nuance/commit/692e07d7168821eb2190b2936dedbb5e16b63713))
- Nightly cargo update 2026-11-05 ([`40b937b`](https://github.com/sorinirimies/nuance/commit/40b937b654e75d19bb74c0a595d888dadec567e4))
- Nightly cargo update 2026-11-04 ([`ed8b36a`](https://github.com/sorinirimies/nuance/commit/ed8b36a5663b4372cf5b194a3e218b4876a3b3c4))
- Nightly dependency upgrade 2026-11-03 ([`2d49644`](https://github.com/sorinirimies/nuance/commit/2d4964416b0571cc05e1ad8b80dab3fa91dc8934))
- Nightly dependency upgrade 2026-10-31 ([`98126b2`](https://github.com/sorinirimies/nuance/commit/98126b2653662141dd5747805b2e42cb080b4af6))
- Bump tui-nuances to 0.1.10 ([`61da1d1`](https://github.com/sorinirimies/nuance/commit/61da1d1c0ff9c6a527f0b031958731d3deeb08e0))

### 📦 Build

- Align tooling with the project template ([`a4bea5f`](https://github.com/sorinirimies/nuance/commit/a4bea5f0cb93e1b14fbfd131d2f583dcc9bf3a43))

### 🔄 CI and release

- **gitea:** Check the MSRV on Gitea too, with the same command as GitHub ([`93a1778`](https://github.com/sorinirimies/nuance/commit/93a1778cb46be0619f7bb9d236ca682cbcccbc9d))
- Download archives to a file so curl retries a dropped transfer, instead of piping into tar ([`5da5276`](https://github.com/sorinirimies/nuance/commit/5da5276101c6f9d673691753c93cf846cf5fd9c7))
- The Dependabot sweep asks for a rebase on conflicts and keeps going after a failed merge ([`8499a86`](https://github.com/sorinirimies/nuance/commit/8499a867d47f0fb538fb72bb95ac55ba0f05ea33))
- Merge green Dependabot PRs, majors included, with a nightly sweep; nightly commits skip ignored lockfiles ([`060dc93`](https://github.com/sorinirimies/nuance/commit/060dc93d38de9ed92452727c1c2dd952b8f8f41e))
- Scan the git history for secrets with gitleaks ([`3f28b33`](https://github.com/sorinirimies/nuance/commit/3f28b33e78773441de9c4ded4953913ea1f4f97a))
- Pin setup-nu by commit and name the install steps ([`94a52ec`](https://github.com/sorinirimies/nuance/commit/94a52ecdbd88d0dd02fd876cbd44d197ad380a4b))

## [0.9.1](https://github.com/sorinirimies/nuance/compare/v0.9.0...v0.9.1) — 2026-10-25

### 🐛 Bug fixes

- **async:** Reuse in-flight git status job across quick prompts, dim pending status ([`771ffee`](https://github.com/sorinirimies/nuance/commit/771ffeeb055649429297f52586271773ac4bd13a))

### 🔄 CI and release

- Enable auto-merge for github-actions updates (including majors) ([`8f2538f`](https://github.com/sorinirimies/nuance/commit/8f2538fcdbc426923cdd56eef020c366e4f7a45f))
- Bump dependabot/fetch-metadata from 2 to 3 (#3) ([`6103573`](https://github.com/sorinirimies/nuance/commit/61035735e92c5fe2f3b536546e76f2f6d0accc83))
- Bump actions/checkout from 4 to 7 (#2) ([`cfc9543`](https://github.com/sorinirimies/nuance/commit/cfc9543ea0b4b31f9f678bb242d58dc321a54430))

## [0.9.0](https://github.com/sorinirimies/nuance/compare/v0.8.1...v0.9.0) — 2026-10-25

### ✨ Features

- Async git prompt — instant draw, background status repaint (closes #1) ([`9087070`](https://github.com/sorinirimies/nuance/commit/908707085112ab793a8521e1e22ca7678d1cbeed))

### 🔄 CI and release

- Bump minimum Nushell to 0.115 for async prompt updates ([`1b365ef`](https://github.com/sorinirimies/nuance/commit/1b365ef941dc558a35d9743729b4e2b0a1c07ff9))
- **release:** Build x86_64-apple-darwin on macos-latest (macos-13 runners are retired; job never started) ([`7430a7c`](https://github.com/sorinirimies/nuance/commit/7430a7c717fd73b72705c1ee9dc0a0bd2fe3a231))

## [0.8.1](https://github.com/sorinirimies/nuance/compare/v0.8.0...v0.8.1) — 2026-10-23

### ✨ Features

- **terminal:** Per-pane by default, opt-in --all-windows (zellij/Ghostty), --session for this shell only ([`5c12250`](https://github.com/sorinirimies/nuance/commit/5c12250b9100af4620ff2b4d2f6eb60b3235c0db))

### 🧪 Tests

- Fix skip message interpolation ([`02b5bc6`](https://github.com/sorinirimies/nuance/commit/02b5bc675edc0bee34c683c5f89acbf9031f54e2))
- Tmux OSC e2e is local-only (flaky on headless CI); detection tests stay in CI ([`337aaf3`](https://github.com/sorinirimies/nuance/commit/337aaf3410f630c3f23f56f596916a4d1ea0a0ba))
- **terminal:** Table-driven multiplexer routing, real tmux/screen detection, tmux OSC e2e; CI installs tmux+screen ([`10e41ef`](https://github.com/sorinirimies/nuance/commit/10e41efd1fb878bcbfd6c3a1d4c68f51fdded010))
- Make test.nu hermetic (state/Ghostty dirs set before sourcing, no reload), assert real config untouched, cover overlay apply/off ([`b8b09f0`](https://github.com/sorinirimies/nuance/commit/b8b09f0d33e255930b61dc401210ec2a5456fdba))

### 🔄 CI and release

- Align fuzz/security with tokenburn+gitkraft (auto-discover fuzz targets, push trigger, gitea fuzz, dependabot + auto-merge) ([`124bb13`](https://github.com/sorinirimies/nuance/commit/124bb1331864ce2de8bcc25357853c305b86fdb3))

## [0.8.0](https://github.com/sorinirimies/nuance/compare/v0.7.1...v0.8.0) — 2026-10-22

### ✨ Features

- **terminal:** Theme the screen through tmux/screen (DCS passthrough) and zellij (Ghostty config overlay); doctor row; hermetic test ([`9d37cb2`](https://github.com/sorinirimies/nuance/commit/9d37cb2d149defe41ed8272bf566f33d2d1185e8))

### 🧪 Tests

- **tui:** Render tests via TestBackend; docs: test count ([`121106e`](https://github.com/sorinirimies/nuance/commit/121106eab9b9a379287ebb77fc3a6e868eb8c982))

## [0.7.1](https://github.com/sorinirimies/nuance/compare/v0.7.0...v0.7.1) — 2026-10-21

### 🐛 Bug fixes

- **ansi:** Clamp colour channels, keep strip/parse_line consistent on unterminated escapes; tui: cast-free move_selection; more tests; fuzz asserts parser agreement ([`f08138a`](https://github.com/sorinirimies/nuance/commit/f08138a7aff4646430b3fce10b4d6db9bc9d7a4b))
- **windows:** '/'-join compact dir, build_prompt without glob ([`a45d019`](https://github.com/sorinirimies/nuance/commit/a45d019d79206c86fef7ddc640dde8702ade8036))
- **windows:** Force LF checkout, normalize backslashes in tilde(), handle POSIX-rooted shorten-path ([`d5e7501`](https://github.com/sorinirimies/nuance/commit/d5e750169851ac0d63ddbc57bb382dc62eba5ae5))

### ♻️ Refactor

- Clippy::pedantic clean; portable PATH lookup (no sh) with tests ([`72aa882`](https://github.com/sorinirimies/nuance/commit/72aa88277eb6fa31d11e37272c902fb382258138))

### 📚 Documentation

- Document fuzzing, add just fuzz ([`e855ac7`](https://github.com/sorinirimies/nuance/commit/e855ac7f96254d01914ca8cb2ec904866fb5aeac))

### 🧪 Tests

- **fuzz:** Add cargo-fuzz targets (ansi_parse, nu_quote) and CI workflow ([`b788041`](https://github.com/sorinirimies/nuance/commit/b78804187fa0eea8b517d67008540172ca72cccc))

### 📦 Dependencies

- Nightly dependency upgrade 2026-10-20 ([`ee9a80a`](https://github.com/sorinirimies/nuance/commit/ee9a80afc75edc326463c3caa4ae57d292b3de07))
- Nightly dependency upgrade 2026-10-18 ([`bb2669d`](https://github.com/sorinirimies/nuance/commit/bb2669d1a7295dabcda76eba5583363bcc83156b))
- Nightly dependency upgrade 2026-10-17 ([`c1204e4`](https://github.com/sorinirimies/nuance/commit/c1204e47010863d36bad20b40fae66a387ff6e55))

### 🔄 CI and release

- Release only when a Cargo.toml requirement changes; direct-dep lock moves merge without a bump ([`8de080b`](https://github.com/sorinirimies/nuance/commit/8de080b3afde456c6cae242f7c56bbaa954ad4bb))
- Stop calling api.github.com (runner can't resolve it); pin/derive Nushell via github.com ([`b468306`](https://github.com/sorinirimies/nuance/commit/b46830651ec58bf29b24ae91df51bbff6d4e201e))
- Cargo-deny + cargo-audit security workflow ([`27314fc`](https://github.com/sorinirimies/nuance/commit/27314fc6482fac6cee529f7b7f5a83531d4ae4c0))

### 🔧 Chores

- **justfile:** Push/pull current branch instead of hardcoded main ([`e0fda87`](https://github.com/sorinirimies/nuance/commit/e0fda87f94e3cec0a5691782aebcf3088e71aa17))
- **justfile:** Skip unconfigured remotes in *-all recipes ([`ed677a5`](https://github.com/sorinirimies/nuance/commit/ed677a5682f19e4158d1784a2195367d957cf711))

## [0.7.0](https://github.com/sorinirimies/nuance/compare/v0.6.3...v0.7.0) — 2026-10-14

### 📚 Documentation

- Move full-screen terminal theme section near the top ([`1e78288`](https://github.com/sorinirimies/nuance/commit/1e7828819b6a789b23fb94415b35e4601bb1e928))
- Re-record terminal theme gif with more visible theme changes ([`b197679`](https://github.com/sorinirimies/nuance/commit/b197679b46e0642ee9bd9d43cd9120cb01ec8ade))
- Add terminal theme tape, gif and README entry ([`6addc33`](https://github.com/sorinirimies/nuance/commit/6addc332825d31cfeae69d63be552b0df24b4ef5))
- Add audit badge ([`3e216d0`](https://github.com/sorinirimies/nuance/commit/3e216d0e463726790e5b49a3c8a348bb70b3a376))
- Add audit badge ([`78fff00`](https://github.com/sorinirimies/nuance/commit/78fff001caa70e155fa6baf2f2127e6989432078))

### 📦 Dependencies

- Nightly dependency upgrade 2026-10-14 ([`fa8425d`](https://github.com/sorinirimies/nuance/commit/fa8425d9d6c157d4c3d39e0637508496f0baf633))
- Nightly dependency upgrade 2026-10-13 ([`ed5bf46`](https://github.com/sorinirimies/nuance/commit/ed5bf4641507d95c3d7dec1928149f04ac2f10b9))
- Nightly dependency upgrade 2026-10-13 ([`a132158`](https://github.com/sorinirimies/nuance/commit/a13215835d62a039ba32129f8567139ffcb8f8f4))

### 🔄 CI and release

- **changelog:** Adopt tokenburn-style cliff.toml (conventional commits, commit/compare links, grouped) ([`c901953`](https://github.com/sorinirimies/nuance/commit/c901953e0dfb272112aaa1093447d4fc4432db77))
- **release:** Git-cliff release notes + auto-update CHANGELOG.md on tag; regenerate changelog ([`6812ed6`](https://github.com/sorinirimies/nuance/commit/6812ed660a73c046c3d925f3779011a492ae4c4d))

### 🔧 Chores

- Atomic vendoring, non-interactive nu guard, cargo-deny, changelog skips deps ([`9560304`](https://github.com/sorinirimies/nuance/commit/9560304163359e7cb2e87b28caf11f544298118e))

## [0.6.3](https://github.com/sorinirimies/nuance/compare/v0.6.2...v0.6.3) — 2026-10-12

### 📦 Dependencies

- Nightly dependency upgrade 2026-10-12 ([`6ede03b`](https://github.com/sorinirimies/nuance/commit/6ede03b050b70f353e61d186c8394846b217f35b))

### 🔄 CI and release

- **security:** Add cargo-audit workflow and just audit recipe ([`ba8849a`](https://github.com/sorinirimies/nuance/commit/ba8849a01fd0d2dac885f6fc0f7ca83bd5a0e418))

## [0.6.2](https://github.com/sorinirimies/nuance/compare/v0.6.1...v0.6.2) — 2026-10-11

### 📦 Dependencies

- Nightly dependency upgrade 2026-10-11 ([`338f2ad`](https://github.com/sorinirimies/nuance/commit/338f2ad7d989a249e588a14d621e1fde0ca7ed4b))
- Nightly dependency upgrade 2026-10-10 ([`4fafdda`](https://github.com/sorinirimies/nuance/commit/4fafdda20c333605ade6cc955b6972d575ad9f61))

## [0.6.1](https://github.com/sorinirimies/nuance/compare/v0.6.0...v0.6.1) — 2026-10-09

### ✨ Features

- 72 themes (everforest-light, ayu-light, duskfox); fix import-here demo ([`bd44576`](https://github.com/sorinirimies/nuance/commit/bd4457652217eb03863a0a8718123990633493a7))

### 📚 Documentation

- Regenerate CHANGELOG ([`6c935df`](https://github.com/sorinirimies/nuance/commit/6c935df8a5bcd8a55a5371800c13cdf3e9a8eade))

### 🧪 Tests

- Portable stderr redirects (Windows) ([`5eda34a`](https://github.com/sorinirimies/nuance/commit/5eda34a0e9a9824a5a741bccc19263b4a81704d8))

## [0.6.0](https://github.com/sorinirimies/nuance/compare/v0.4.2...v0.6.0) — 2026-10-09

### ✨ Features

- Safety net, color fallback, user styles, completions, share strings, git modes, golden snapshots, split prompt sources ([`1adbec7`](https://github.com/sorinirimies/nuance/commit/1adbec71ddacc9b8091c7068823b28a8ffaa2230))
- Generic game-flavoured names + 10 new themes/styles/looks (heist, hollow cavern, portals, bonfire, farm, fighting, boons, climb, skillcheck, sandbox); generated gallery ([`df73401`](https://github.com/sorinirimies/nuance/commit/df73401b21513ee2406f58391857f6373b9efc75))
- Single-call git status (4x faster), operation state, adaptive path shortening, ASCII fallback, HUD right-prompt opt-out ([`2b53e3d`](https://github.com/sorinirimies/nuance/commit/2b53e3dfe7565fc438ba1126c8d0260534b34dd8))

### 🐛 Bug fixes

- External commands that are not installed no longer raise (os-dark-mode on Linux, git/whoami); $nu.home-dir instead of $env.HOME ([`ee8a0a5`](https://github.com/sorinirimies/nuance/commit/ee8a0a591d5ea78cb67dc42be2e38f53026d855c))
- **docs:** Re-record doctor/picker/welcome/transient/modules GIFs; doctor shows ~ paths ([`9bb6972`](https://github.com/sorinirimies/nuance/commit/9bb69727b2a0aa8f1d430138c6df2dc3feee768b))

### 📚 Documentation

- Regenerate CHANGELOG ([`fe49536`](https://github.com/sorinirimies/nuance/commit/fe495361de2bfcc969a872632700a204b5ca5e4a))

### 🧪 Tests

- Run the gallery check with the current nu binary ([`3c1b7c0`](https://github.com/sorinirimies/nuance/commit/3c1b7c051ad42d6153c09c4f51eb55b656b47772))

## [0.4.2](https://github.com/sorinirimies/nuance/compare/v0.5.2...v0.4.2) — 2026-10-09

### ✨ Features

- Clair Obscur: Expedition 33, better Mario, game themes/styles, 13 new styles, 8 new themes ([`2412533`](https://github.com/sorinirimies/nuance/commit/2412533b7d0ea5f0f86b564719e27ba0ad5ff5bd))

## [0.5.0](https://github.com/sorinirimies/nuance/compare/v0.4.0...v0.5.0) — 2026-10-07

### 🐛 Bug fixes

- Doctor crashed when the autoload file is missing; whoami fallback ([`793627e`](https://github.com/sorinirimies/nuance/commit/793627eb25be91372899f4ff468e078f02fbccf8))
- **ci:** Nu 0.114 compatibility; add CLI integration tests, new demo tapes, docs ([`106f15b`](https://github.com/sorinirimies/nuance/commit/106f15bd79337aab19f2d4078acb10012514ffff))

### 📚 Documentation

- Re-record every demo GIF; add configure tape; faster pickers; push LFS to Gitea starscream ([`c116a3c`](https://github.com/sorinirimies/nuance/commit/c116a3ce8796b752e8e423222b4c3e27b8df107c))

## [0.4.0](https://github.com/sorinirimies/nuance/compare/v0.3.0...v0.4.0) — 2026-10-07

### ✨ Features

- 25 new themes, theme import, per-directory themes, configure wizard, doctor ([`b89007b`](https://github.com/sorinirimies/nuance/commit/b89007b79c67594f5a15e55da23476f9f75dd990))
- Transient prompt, context modules (status/jobs/ssh/root/venv/nix/lang/k8s), pastel + devbar styles ([`628eb15`](https://github.com/sorinirimies/nuance/commit/628eb156a3110022b1a225b7e3a1051f8a19e5d7))
- Segment engine, style registry, WCAG-checked palettes; add agnoster/skyline/pills styles ([`1522a98`](https://github.com/sorinirimies/nuance/commit/1522a986a72115341bc65fc6f58f18659456aa1a))

## [0.2.17](https://github.com/sorinirimies/nuance/compare/v0.2.16...v0.2.17) — 2026-10-06

### 📦 Dependencies

- Nightly dependency upgrade 2026-10-06 ([`7db14e5`](https://github.com/sorinirimies/nuance/commit/7db14e5255edbc2c30806195f9f6357e2ef0c110))

### 🔄 CI and release

- Nightly job upgrades Cargo.toml requirements; justfile: add missing recipes; ignore .codegraph ([`c499668`](https://github.com/sorinirimies/nuance/commit/c4996686808d151db524b1882650f271ecee809a))
- Release only when a direct dependency changes; fix mirror push gate; add downloads badge ([`5f4a8c2`](https://github.com/sorinirimies/nuance/commit/5f4a8c2e2cb0c3062cad3166d6b4a9bab3974401))

## [0.2.16](https://github.com/sorinirimies/nuance/compare/v0.2.15...v0.2.16) — 2026-10-04

### 📦 Dependencies

- Nightly dependency upgrade 2026-10-04 ([`01141c2`](https://github.com/sorinirimies/nuance/commit/01141c2c810e5a92a65bef1e2aad375d05f7c8ba))

## [0.2.15](https://github.com/sorinirimies/nuance/compare/v0.2.14...v0.2.15) — 2026-10-03

### 📦 Dependencies

- Nightly dependency upgrade 2026-10-03 ([`f8cc751`](https://github.com/sorinirimies/nuance/commit/f8cc75103342b06a8d006bcdee269243fdcdf2e9))

## [0.2.14](https://github.com/sorinirimies/nuance/compare/v0.2.13...v0.2.14) — 2026-10-01

### 📦 Dependencies

- Nightly dependency upgrade 2026-10-01 ([`d9168c5`](https://github.com/sorinirimies/nuance/commit/d9168c51c54c18fb5c2b6907da3d16b804d9264f))

## [0.2.13](https://github.com/sorinirimies/nuance/compare/v0.2.12...v0.2.13) — 2026-09-26

### 📦 Dependencies

- Nightly dependency upgrade 2026-09-26 ([`57e121c`](https://github.com/sorinirimies/nuance/commit/57e121c3623c9a2176ceed869346f0268a51689a))

## [0.2.12](https://github.com/sorinirimies/nuance/compare/v0.2.11...v0.2.12) — 2026-09-24

### 📦 Dependencies

- Nightly dependency upgrade 2026-09-24 ([`b499b72`](https://github.com/sorinirimies/nuance/commit/b499b72701a0cf9ff691d3e5114e97767d7df988))

## [0.2.11](https://github.com/sorinirimies/nuance/compare/v0.2.10...v0.2.11) — 2026-09-23

### 📦 Dependencies

- Nightly dependency upgrade 2026-09-23 ([`85f3c39`](https://github.com/sorinirimies/nuance/commit/85f3c393cd0039acd4907f0d49dc305316af51f8))

## [0.2.10](https://github.com/sorinirimies/nuance/compare/v0.2.9...v0.2.10) — 2026-09-22

### 📦 Dependencies

- Nightly dependency upgrade 2026-09-22 ([`b2e85b8`](https://github.com/sorinirimies/nuance/commit/b2e85b865e3fe491c85955a9e0c08df1b788ef2b))

## [0.2.9](https://github.com/sorinirimies/nuance/compare/v0.2.8...v0.2.9) — 2026-09-19

### 📦 Dependencies

- Nightly dependency upgrade 2026-09-19 ([`453b4e4`](https://github.com/sorinirimies/nuance/commit/453b4e459a5800237a66da0216a289f611696c9f))

## [0.2.8](https://github.com/sorinirimies/nuance/compare/v0.2.7...v0.2.8) — 2026-09-17

### 📦 Dependencies

- Nightly dependency upgrade 2026-09-17 ([`26efb61`](https://github.com/sorinirimies/nuance/commit/26efb61757c81db3f03336e56370a671efbac5eb))

## [0.2.7](https://github.com/sorinirimies/nuance/compare/v0.2.6...v0.2.7) — 2026-09-15

### 📦 Dependencies

- Nightly dependency upgrade 2026-09-15 ([`27d269e`](https://github.com/sorinirimies/nuance/commit/27d269e0b7a923570c87e23cf3853e9e7f6ec590))

## [0.2.6](https://github.com/sorinirimies/nuance/compare/v0.2.5...v0.2.6) — 2026-09-12

### 🐛 Bug fixes

- Correct justfile remote names (gitea-microlab/starscream -> gitea/gitea_starscream); fix nu str downcase deprecation in test.nu ([`a57d05c`](https://github.com/sorinirimies/nuance/commit/a57d05c6c1aabb09685e033ad04ce4afa944f8dd))

### 📦 Dependencies

- Nightly dependency upgrade 2026-09-12 ([`ec7b9ac`](https://github.com/sorinirimies/nuance/commit/ec7b9ac34566393725dfd38acd13a8a2a375b82f))

## [0.2.5](https://github.com/sorinirimies/nuance/compare/v0.2.4...v0.2.5) — 2026-09-10

### 📦 Dependencies

- Nightly dependency upgrade 2026-09-10 ([`f1558a7`](https://github.com/sorinirimies/nuance/commit/f1558a704e54bf18b8036dec88ec84e6e2d47903))

## [0.2.4](https://github.com/sorinirimies/nuance/compare/v0.2.3...v0.2.4) — 2026-09-08

### 📦 Dependencies

- Nightly dependency upgrade 2026-09-08 ([`52348c7`](https://github.com/sorinirimies/nuance/commit/52348c7747ce26b9272e0b29ea053a607eecdd9e))

## [0.1.1](https://github.com/sorinirimies/nuance/compare/v0.1.0...v0.1.1) — 2026-08-20

### 🔄 CI and release

- Retest Gitea Actions trigger ([`80e2663`](https://github.com/sorinirimies/nuance/commit/80e26632e823ae9bdba95ea9a3d84f6e94b1c249))

## [0.1.0](https://github.com/sorinirimies/nuance/releases/tag/v0.1.0) — 2026-08-19

### 📚 Documentation

- Add badges to README ([`e68cde2`](https://github.com/sorinirimies/nuance/commit/e68cde26e10c4f91a92d018e37506c901f40210a))

### 🧪 Tests

- Pin XDG_CONFIG_HOME/CACHE_HOME/DATA_HOME per-test (fix CI flakiness) ([`00cd63e`](https://github.com/sorinirimies/nuance/commit/00cd63e7f409ea8c9aebc1153b07c4109c437675))

### 🔄 CI and release

- Fix GitHub Release creation (both GitHub + Gitea workflows) ([`4c6f56c`](https://github.com/sorinirimies/nuance/commit/4c6f56cd78dec6161704cd38e95066b1bdf560cf))


