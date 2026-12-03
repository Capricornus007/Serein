<!-- Evidence for the 772b5d7a upstream merge (28 commits, upstream 59925a0f). -->

# Half-merges the 28-commit upstream sync exposed

`772b5d7a` merged `upstream/main` (`59925a0f`, 28 commits) into this fork with all 15 conflict
files resolved and no conflict markers left. Compiling still failed four times on `native-client`,
and every failure was the same shape: **git merged cleanly while the two halves of a feature did
not.** A caller arrived from upstream while its declaration stayed behind on this fork (or the
other way round), so the tree was consistent per-file and broken per-feature.

This records each case, why it passed the merge, and what closed it.

## Why "zero conflicts" hid these

`git merge` reconciles *text*. Both sides of a half merge agree on every overlapping line, so the
merge base diff never touches the declaration file:

- a new caller lands in `main.rs` / `watch.rs` / `sign_in.rs` because that file had no conflicting
  text near it;
- the enum variant, constant, struct field or `Cargo.toml` entry it needs lives in another file,
  which this fork had modified (deleting a feature, keeping an old shape) — again no overlap, so
  the merge keeps ours;
- the result compiles per-file but not per-crate.

The second amplifier is the local check gap: `cargo clippy --all-targets` enables dev fixtures
(`test-support` is a `[dev-dependencies]` entry, examples are `required-features = ["demo"]`, and
call sites are `#[cfg(feature = "demo")]`), which masks missing declarations until the production
step `cargo check --locked -p serein --bin serein --no-default-features` runs. See the "Local
coverage boundary" section below, and `AGENTS.md`'s delivery checks.

## The ten cases

| # | Type | Files | Why the merge stayed clean |
| - | ---- | ----- | -------------------------- |
| 1 | Leftover conflict-marker text | 10 files under `apps/desktop`, `crates` | Conflict *labels* were written into the file as content, not resolved; nothing conflicted afterwards |
| 2 | Enum variant without its declaration | `extensions/sdk/src/lib.rs` | The SDK's `MessageEventKind` kept 3 variants; the host enum and `extension_events`/`extensions` callers already used `Shown` from other files |
| 3 | Constant without its declaration | `apps/desktop/src/extension_bridge.rs` | Upstream's `DRAFT_STATUS_DELAY` call sites landed; the `const` next to `MESSAGE_EVENT_INTERVAL` did not |
| 4 | Struct fields without their declaration | `crates/local-store/src/lib.rs`, `apps/desktop/src/extension_bridge.rs` | Upstream's `Action { icon, placement, menu, toggle, icon_on, needs_draft }` and `Call::unwatch` were called; this fork's structs kept the narrower shapes |
| 5 | Generic type alias swap | `extensions/sdk/src/manifest.rs` | `Manifest` became `ManifestWithActions<A>` upstream; ours kept the plain struct, so `PlacementManifest` did not exist |
| 6 | Single-slot vs multi-slot state | `crates/client-core/src/voice.rs`, `crates/discord-gateway/src/voice.rs`, `crates/ui/src/voice.rs`, `apps/desktop/src/voice.rs`, `apps/desktop/src/watch.rs` | Callers moved to `[Option<Id>; MAX_WATCHED_STREAMS]`; this fork's `Call` and the bridge kept `watching: Option<Id>` in files that did not conflict |
| 7 | Method removed by a refactor | `apps/desktop/src/main.rs`, `apps/desktop/src/sign_in.rs` | Upstream's `Desktop` gained `credential_retry_available`, `current_login`, `plaintext_save_pending`, `authorized`; the literals and readers were taken, the declarations were not |
| 8 | Undeclared dependency | `apps/desktop/Cargo.toml` | `spelling.rs` calls `sys_locale::get_locale()` on both sides; this fork's manifest never declared `sys-locale` |
| 9 | Missing module and helper | `crates/ui/src/lib.rs`, `crates/ui/src/text_menu.rs`, `crates/ui/src/spelling.rs` | `mod server_privacy` was dropped from the module list while `server_privacy.rs` existed; `ComposerSpelling` and the `spellbook`/`whatlang`/`resvg` deps were likewise left behind |
| 10 | Signature drift | `crates/discord-voice/src/transport.rs` | `run_with_identity` took one stream receiver; callers already passed the `stream_playout::Sources` array |
| 11 | Local binding lost while clearing labels | `apps/desktop/examples/profile_preview.rs` | The stray conflict labels were removed with the `let voice_ptt` line that sat under one of them; the example builds only behind `required-features = ["demo"]`, so the production build never compiled it |

Two of these (**#4**'s `call.unwatch` and **#8**'s `sys_locale`) predate this merge: `bab4fe06`
already referenced both without defining them, the same shape left by `945966ec`. Eleven of them
are now fixed; they surface now because the upstream callers make the broken paths reachable in
the production build. So are **#4**, **#8** and **#11** pre-existing from `945966ec`, which left
`voice_ptt` used but never declared in the demo-only example — a third latent break that only a
GTK-capable runner with the `demo` feature can expose.

## Local coverage boundary

Only CI's GTK-capable runner can compile the desktop binary; locally `serein -> platform ->
gtk4-sys`/`gsk4-sys` fails in its build script with no `libgtk-4-dev` and no `libclang-dev`
(non-root). What was verified locally, and how:

| Check | Result | What it covers |
| ----- | ------ | -------------- |
| `cargo fetch --locked` | pass | manifest and lockfile agree |
| `cargo fmt --all --check` | pass | formatting; caught case #1 |
| `cargo clippy --locked -p <crate> --all-targets`, 13 crates | 0 errors | `ui`, `extensions`, `serein-extension-sdk`, `test-support`, `discord-gateway`, `replay-bench`, `client-core`, `discord-api`, `discord-protocol`, `model`, `diagnostics`, `session-cache`, `local-store`, `discord-voice` |
| `cargo tree -p serein --no-default-features` | `test-support` present only via `[dev-dependencies]` | dev fixtures stay out of the production bin |
| per-crate file diff against `upstream/main` | `apps/desktop` differs from upstream in exactly one file (`examples/profile_preview.rs`, the fork's `--voice-ptt` fixture) | the rest of the desktop crate matches upstream |
| `AppPreferences` field diff | 47 -> 49 fields, none of the fork's lost | the two added fields are upstream's, nothing overwritten |

What local checks cannot cover, by construction:

- the production binary build (`--no-default-features` of the bin that links GTK);
- anything that only fails with dev fixtures disabled, which is the class of bugs above.

Approximation used instead: audit each divergence against its source of truth, check the
declaration side of every symbol the callers use, and confirm the production feature graph plus the
`#[cfg(feature = "demo")]` guards.

### Full-tree reconciliation against `upstream/main`

After the repeated rounds, the divergence was enumerated for every `.rs` file in the workspace
rather than crate by crate: 16 files differ from `59925a0f`, and each was classified as either a
deliberate fork choice or a defect.

| Divergent file | Disposition |
| -------------- | ----------- |
| `apps/desktop/examples/profile_preview.rs` | fork's `--voice-ptt` offline fixture (case 11) |
| `crates/platform/src/hotkeys.rs` | the `needless_bool` fix (Linux tail expression) |
| `crates/client-core/src/permissions.rs` | `own_roles_in_guild` + `live_member_name_color` added for the merged `ui` |
| `crates/local-store/src/lib.rs` | `grouped_plugins` + `plugin_bar_left` (case 7) |
| `crates/ui/src/timeline.rs` | `typing::overlay` call without the dropped `dense` parameter |
| `crates/ui/src/typing.rs` | fork's `typing.rs` signature; upstream's two role-color tests need the removed `composer_status` feature |
| `crates/discord-api/src/server_admin.rs`, `crates/discord-voice/src/video_receive.rs`, `crates/extensions/src/discovery.rs`, `crates/ui/src/group_menu.rs`, `crates/ui/src/search.rs`, `tools/xtask/src/main.rs`, `extensions/sdk/src/lib.rs` | fork-side differences upstream does not have; no caller references a missing symbol |
| `crates/extensions/tests/app_contract.rs`, `crates/extensions/tests/sdk.rs` | fork's tests; upstream's added cases cover features this fork removed |
| `extensions/sdk/src/interface_tweaks.rs` | `BackgroundEffectsOutput` belongs to the removed `background_effects` capability and is unreferenced |

Running the exact `xtask` gate (`cargo clippy --locked -p <crate> --all-targets -- -D warnings`)
over all 14 locally compilable crates returns clean, including `platform` and `ui`, which closes
the lint class that the plain `clippy` sweep missed because it does not deny warnings.

## Rounds against `native-client`

| run | commit | conclusion | caused |
| --- | ------ | ---------- | ------ |
| 47178658306 | `6de8f344` | failure | 23 desktop errors (cases 4, 6, 7) |
| 47183720290 | `93685652` | failure | 7 errors (cases 7, 8, 10) |
| 47189347511 | `82a70c7a` | cancelled | superseded by a later push (`concurrency: cancel-in-progress`) |
| 47192023634 | `85912c0b` | cancelled | superseded by a later push |
| 47193986358 | `c330bae6` | failure | `voice_ptt` in the demo-only example (case 11) |
| 47198609019 | `11f0e980` | see note | final run containing all fixes |

`extension-sdk` and `security` both went from failure to success on the runs after `6de8f344`; the
`security` failure is RUSTSEC-2026-0620, handled separately by ignoring the advisory with its
rationale in `ci.yml`.

## Related notes

- [upstream-merge-locale-keys](../upstream-merge-locale-keys/README.md): why the merge drops 7
  `zh-TW`/`zh-CN` keys (upstream removed the feature; the merged Rust tree has no reference to
  them).